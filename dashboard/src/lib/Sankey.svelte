<script>
    import Papa from 'papaparse';
    import { parquetRead, parquetMetadata } from 'hyparquet';
    import { base } from '$app/paths';
    import { browser } from '$app/environment';
    import { afterNavigate, replaceState } from '$app/navigation';
    import Icon from "@iconify/svelte";
    import { slide } from 'svelte/transition';
    import { computeEnergyLayout, computeWaterLayout } from './energyLayout.js';
    import { buildNodeTable } from './tableLayout.js';
    import { weatherEmissionsDownloadMapping } from './scenarios.js';

    const sspMapping = { 'ssp3': 'Low', 'ssp5': 'High' };
    const rcpMapping = { 'rcp45': 'Moderately hotter and drier', 'rcp85': 'Severely hotter and drier' };
    const rcpEmissionsMapping = { 'rcp45': 'moderate emissions constraints', 'rcp85': 'no emissions constraints' };
    const sspShortName = { 'ssp3': 'LowPopGDP', 'ssp5': 'HighPopGDP' };
    const rcpShortName = { 'rcp45': 'ModHotDry_ModConstraints', 'rcp85': 'SevHotDry_NoConstraints' };
    const climateMapping = { 'cooler': 'Cooler', 'hotter': 'Hotter', };
    const diagramMapping = {'Energy & Water': 'Integrated Energy & Water', 'Energy': 'Energy', 'Water': 'Water'};
    const waterUnitMapping = {'km3': 'Cubic Kilometers', 'billion_gallons': 'Billion Gallons', 'million_acre_ft': 'Million Acre-Feet'};
    const energyUnitMapping = {'EJ': 'Exajoules', 'quads': 'Quads', 'terawatt_hours': 'Terawatt-hours'};

    // ---- Tooltip formatting helpers ----
    const unitShortName = {
        'EJ': 'EJ', 'quads': 'quads', 'terawatt_hours': 'TWh',
        'km3': 'km³', 'billion_gallons': 'billion gal', 'million_acre_ft': 'million acre-ft'
    };
    // Parquet values are EJ (energy) and km^3 (water); multiply to get the selected unit.
    const UNIT_FACTORS = {
        'EJ': 1, 'quads': 0.947817, 'terawatt_hours': 277.7778,
        'km3': 1, 'billion_gallons': 264.172, 'million_acre_ft': 0.810714
    };
    const NODE_HOVER_MAX_INPUTS = 8;
    const thousandsFmt = new Intl.NumberFormat('en-US', { minimumFractionDigits: 3, maximumFractionDigits: 3 });

    function unitLabel(units) {
        const u = String(units ?? '').trim();
        if (!u) return 'EJ';
        return unitShortName[u] ?? u;
    }

    /** 3 decimal places, or 3 significant figures when |v| < 0.1. */
    function formatFlowValue(v) {
        const n = Number(v);
        if (!Number.isFinite(n)) return '–';
        if (n === 0) return '0';
        if (Math.abs(n) >= 0.1) return thousandsFmt.format(n);
        return String(Number(n.toPrecision(3)));
    }

    function formatWithUnits(v, units) {
        return `${formatFlowValue(v)} ${unitLabel(units)}`;
    }

    function formatPct(p) {
        if (!Number.isFinite(p)) return '–';
        if (p > 0 && p < 0.001) return '<0.1%';
        return `${(p * 100).toFixed(1)}%`;
    }

    function escapeHtml(s) {
        return String(s ?? '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
    }

    function displayValue(row) {
        const uv = parseFloat(row.unit_value);
        return Number.isFinite(uv) ? uv : (parseFloat(row.value) || 0);
    }

    /**
     * nodeFlows: Map(label -> { in: Map(units -> Map(source -> value)), out: Map(units -> total) })
     * Returns an HTML string per frame label for the node hover template.
     */
    function buildNodeHover(frameLabels, nodeFlows) {
        return frameLabels.map(label => {
            const info = nodeFlows.get(label);
            if (!info) return '';
            const lines = [];
            if (info.in.size > 0) {
                for (const [units, bySource] of info.in) {
                    let total = 0;
                    for (const v of bySource.values()) total += v;
                    lines.push(`Total in: ${formatWithUnits(total, units)}`);
                    lines.push('Inputs:');
                    const sorted = [...bySource.entries()].sort((a, b) => b[1] - a[1]);
                    const shown = sorted.slice(0, NODE_HOVER_MAX_INPUTS);
                    const rest = sorted.slice(NODE_HOVER_MAX_INPUTS);
                    for (const [src, v] of shown) {
                        const share = total > 0 ? v / total : NaN;
                        lines.push(`&nbsp;&nbsp;${escapeHtml(src)}: ${formatWithUnits(v, units)} (${formatPct(share)})`);
                    }
                    if (rest.length > 0) {
                        const restSum = rest.reduce((s, [, v]) => s + v, 0);
                        const share = total > 0 ? restSum / total : NaN;
                        lines.push(`&nbsp;&nbsp;Other (${rest.length}): ${formatWithUnits(restSum, units)} (${formatPct(share)})`);
                    }
                }
            } else {
                for (const [units, total] of info.out) {
                    lines.push(`Total out: ${formatWithUnits(total, units)}`);
                }
            }
            return lines.join('<br>');
        });
    }

    const detailLevels = [
        { label: 'Low', value: '1' },
        { label: 'Medium', value: '2' },
        { label: 'High', value: '3' }
    ];

    let layoutWarnings = [];

    // This is the actual Sankey trace height used by the layout solver.
    // Controls are placed in Plotly's bottom margin, not inside this area.
    const PLOT_HEIGHT_PX = 600;
    const NODE_PAD_PX = 10;

    // ---- Performance instrumentation (dev only; visible in DevTools Performance panel + console) ----
    const PERF_LOG = import.meta.env.DEV;
    function logTiming(label, start) {
        if (!PERF_LOG) return;
        try { performance.measure(`sankey: ${label}`, { start }); } catch { /* older browsers */ }
        console.debug(`[sankey perf] ${label}: ${(performance.now() - start).toFixed(1)} ms`);
    }

    // Columns the client actually uses from the flow parquets. Intersected with the
    // file schema at load time, so files without some columns (water has no positions) are fine.
    const PARQUET_COLUMNS = [
        'scenario', 'region', 'year', 'source', 'target', 'source_position', 'target_position',
        'level', 'value', 'color', 'units', 'diagram', 'ssp', 'rcp', 'source_key'
    ];

    // Files behind each diagram and level of detail. Energy level 3 files also hold level 4.
    // The energy-water diagram is the energy files plus the water rows that join them;
    // the water file holds all three levels, so its rows are filtered by level.
    function datasetFiles(diagram, level) {
        if (diagram === 'Water') return [{ file: 'gcam_usa_water.parquet', level: Number(level) }];
        const energy = [{ file: 'gcam_usa_energy_l0.parquet' }, { file: `gcam_usa_energy_l${level}.parquet` }];
        return diagram === 'Energy' ? energy : [...energy, { file: `gcam_usa_energy_water_l${level}.parquet` }];
    }
    const NODE_TABLE_FILE = {
        'Energy': 'gcam_usa_energy_nodes.parquet',
        'Water': 'gcam_usa_energy_water_nodes.parquet',
        'Energy & Water': 'gcam_usa_energy_water_nodes.parquet'
    };
    const RENDER_DEBOUNCE_MS = 80;
    const FRAME_CACHE_MAX = 24;

    // Plotly skips a node's x AND y when either is exactly 0 (`if (node.x[i] && node.y[i])`
    // in its sankey renderer) and lets d3-sankey place that node instead. Used both for our
    // initial frame coordinates and for positions Plotly writes back after a drag.
    const nonZero = v => (v <= 0 ? 1e-6 : v);

    // Plotly's sankey renderer fades every link from opacity 0 to 1 over a hardcoded 500 ms on
    // any render that is not the graph div's first (it checks for a <g class="first-render">
    // marker in the info layer). Year changes are plain Plotly.redraw calls (the sankey trace is
    // not animatable), so the whole diagram blinks. Removing the marker right before such a
    // redraw makes Plotly draw links at full opacity.
    function suppressLinkFade(gd) {
        gd?.querySelector('g.infolayer > g.first-render')?.remove();
    }

    async function fetchParquet(fileName) {
        const response = await fetch(`${base}/${fileName}`);

        if (!response.ok) {
            throw new Error(`Failed to fetch ${fileName}: ${response.status}`);
        }

        const file = await response.arrayBuffer();
        let rows = [];

        await parquetRead({
            file,
            rowFormat: 'object',
            onComplete: (data) => {
                rows = data;
            }
        });

        return rows;
    }

    // 8 rows x 12 columns US cartogram layout
    const stateGrid = [
        ['AK', null, null, null, null, null, null, null, null, null, 'ME'],
        [null, null, null, null, null, 'WI', null, null, null, 'VT', 'NH'],
        ['WA', 'ID', 'MT', 'ND', 'MN', 'IL', 'MI', null, 'NY', 'MA', null],
        ['OR', 'NV', 'WY', 'SD', 'IA', 'IN', 'OH', 'PA', 'NJ', 'CT', 'RI'],
        ['CA', 'UT', 'CO', 'NE', 'MO', 'KY', 'WV', 'VA', 'MD', 'DE', null],
        [null, 'AZ', 'NM', 'KS', 'AR', 'TN', 'NC', 'SC', 'DC', null, null],
        [null, null, null, 'OK', 'LA', 'MS', 'AL', 'GA', null, null, null],
        ['HI', null, null, 'TX', null, null, null, null, 'FL', null, null]
    ];

    const ssps = ['ssp3', 'ssp5']; // backend identifiers 
    let selectedSSP = ssps[0]; // default to 'ssp3'

    const rcps = ['rcp45', 'rcp85']; // backend identifiers 
    let selectedRCP = rcps[0]; // default to 'rcp45'
    
    const diagrams = ['Energy & Water', 'Energy', 'Water'];  // backend identifiers 
    let selectedDiagram = diagrams[0]; // default to 'Energy & Water'

    const water_units = ['km3', 'billion_gallons', 'million_acre_ft'];  // backend identifiers
    let selectedWaterUnits = water_units[0]; // default to km3

    const energy_units = ['EJ', 'quads', 'terawatt_hours'];  // backend identifiers
    let selectedEnergyUnits = energy_units[0]; // default to EJ

    let activeData = null;          // { key: 'diagram|level', nodeTable, levels: [{ index, level }] }
    let fileCache = {};             // parquet file -> row index
    let pendingFiles = {};
    let nodeTableCache = {};        // nodes parquet file -> Map(node -> row)
    let isLoadingData = false;
    const frameCache = new Map();  // render key -> { frames, labels, warnings }
    let renderTimer = null;
    const prefetched = new Set();   // diagrams whose other levels were prefetched
    let selectedStates = ['CA'];
    let selectedDetailLevel = '1'; // maps to 1, 2, 3 (always includes level 0)
    let renderCounter = 0;
    let lastRenderKey = null;  // render key of the diagram currently on screen
    let currentSelectedYear = null;
    let layoutErrorMessage = '';

    const rcpRegex = /rcp[0-9]+/i;
    const sspRegex = /ssp[0-9]+/i;

    const colorPalettes = [
        {
            value: 'energy-water',
            label: 'Simple'
        },
        {
            value: 'data',
            label: 'By Energy Type'
        },
        {
            value: 'interpolated',
            label: 'Interpolated'
        }
    ];
    const energyWaterPalette = {
        energy: 'rgba(238, 118, 24, 0.6)',
        water: 'rgba(0, 177, 209, 0.6)',
        electricity: 'rgba(252, 207, 18, 0.6)',
        losses: 'rgba(105, 105, 105, 0.6)'
    };

    let selectedColorPalette = 'data';

    // ---- Shareable links ----
    // Every selection is mirrored into the query string so a URL reproduces the view.
    // Values read from a URL are checked against the allowed options; anything unknown
    // is ignored and the default stays.
    const allStates = stateGrid.flat().filter(Boolean);
    const diagramParam = { 'Energy & Water': 'energy-water', 'Energy': 'energy', 'Water': 'water' };
    const diagramFromParam = Object.fromEntries(Object.entries(diagramParam).map(([k, v]) => [v, k]));
    const weatherGHGParam = { 'rcp45': 'modhot', 'rcp85': 'sevhot' };
    const weatherGHGFromParam = Object.fromEntries(Object.entries(weatherGHGParam).map(([k, v]) => [v, k]));
    const popGDPParam = { 'ssp3': 'low', 'ssp5': 'hi' };
    const popGDPFromParam = Object.fromEntries(Object.entries(popGDPParam).map(([k, v]) => [v, k]));

    function pick(value, allowed) {
        return allowed.includes(value) ? value : null;
    }

    function readUrlState() {
        const q = new URLSearchParams(window.location.search);
        selectedDiagram = diagramFromParam[q.get('diagram')] ?? selectedDiagram;
        selectedSSP = popGDPFromParam[q.get('popgdp')] ?? selectedSSP;
        selectedRCP = weatherGHGFromParam[q.get('weatherghg')] ?? selectedRCP;
        selectedDetailLevel = pick(q.get('detail'), detailLevels.map(d => d.value)) ?? selectedDetailLevel;
        selectedColorPalette = pick(q.get('palette'), colorPalettes.map(p => p.value)) ?? selectedColorPalette;
        selectedEnergyUnits = pick(q.get('energy_units'), energy_units) ?? selectedEnergyUnits;
        selectedWaterUnits = pick(q.get('water_units'), water_units) ?? selectedWaterUnits;
        const states = (q.get('states') ?? '').toUpperCase().split(',').filter(s => allStates.includes(s));
        if (states.length > 0) selectedStates = [...new Set(states)];
        const year = Number(q.get('year'));
        if (Number.isInteger(year) && year > 0) currentSelectedYear = year;
    }

    function buildShareUrl(diagram, ssp, rcp, states, detail, palette, energyUnits, waterUnits, year) {
        const url = new URL(window.location.href);
        const q = new URLSearchParams({
            diagram: diagramParam[diagram],
            weatherghg: weatherGHGParam[rcp], popgdp: popGDPParam[ssp],
            states: states.join(','), detail, palette,
            energy_units: energyUnits, water_units: waterUnits
        });
        if (year != null) q.set('year', String(year));
        url.search = q.toString();
        return url;
    }

    // replaceState needs the SvelteKit router fully started, which is only guaranteed
    // once the initial navigation has completed (onMount can run before that).
    let routerReady = false;
    if (browser) readUrlState();
    afterNavigate(() => { routerReady = true; });

    $: if (browser && routerReady) {
        const url = buildShareUrl(selectedDiagram, selectedSSP, selectedRCP, selectedStates, selectedDetailLevel,
            selectedColorPalette, selectedEnergyUnits, selectedWaterUnits, currentSelectedYear);
        if (url.href !== window.location.href) replaceState(url, {});
    }

    let linkCopied = false;
    async function copyShareLink() {
        try {
            await navigator.clipboard.writeText(window.location.href);
            linkCopied = true;
            setTimeout(() => { linkCopied = false; }, 2000);
        } catch (err) {
            console.error('Copy link failed:', err);
        }
    }

    // Collapsible Visualization Options sections (collapsed by default)
    let expandedSections = { palette: false, flows: false, waterUnits: false, energyUnits: false };
    function toggleSection(key) {
        expandedSections = { ...expandedSections, [key]: !expandedSections[key] };
    }

    // Current-choice summaries shown in collapsed headers
    $: paletteLabel = colorPalettes.find(p => p.value === selectedColorPalette)?.label ?? '';
    $: diagramLabel = selectedDiagram;
    $: waterUnitLabel = waterUnitMapping[selectedWaterUnits];
    $: energyUnitLabel = energyUnitMapping[selectedEnergyUnits];

    function normalizeLabel(value) {
        return String(value ?? '').trim().toLowerCase();
    }

    function isElectricityNode(label) {
        const name = normalizeLabel(label);

        return (
            name === 'electricity' ||
            name.includes('electricity') ||
            name.includes('electric power') ||
            name.includes('power grid')
        );
    }

    function isLossNode(label) {
        const name = normalizeLabel(label);

        return (
            name.includes('loss') ||
            name.includes('waste') ||
            name.includes('reject')
        );
    }

    function parseColor(color) {
        if (!color) return [128, 128, 128];
        const hex = color.trim().replace(/^#/, '');
        if (hex.length === 6) {
            return [
                parseInt(hex.slice(0, 2), 16),
                parseInt(hex.slice(2, 4), 16),
                parseInt(hex.slice(4, 6), 16)
            ];
        }
        if (hex.length === 3) {
            return [
                parseInt(hex[0] + hex[0], 16),
                parseInt(hex[1] + hex[1], 16),
                parseInt(hex[2] + hex[2], 16)
            ];
        }
        const rgbMatch = color.match(/rgba?\(\s*([\d.]+)\s*,\s*([\d.]+)\s*,\s*([\d.]+)/i);
        if (rgbMatch) {
            return [parseFloat(rgbMatch[1]), parseFloat(rgbMatch[2]), parseFloat(rgbMatch[3])];
        }
        return [128, 128, 128];
    }

    function colorWithAlpha(color, alpha = 0.35) {
        if (!color) return `rgba(0, 0, 0, ${alpha})`;

        const [r, g, b] = parseColor(color);
        return `rgba(${r}, ${g}, ${b}, ${alpha})`;
    }

    function getEnergyWaterFlowType(row) {
        // A flow ending in losses is always gray.
        if (isLossNode(row.target)) {
            return 'losses';
        }

        // Water flows are blue, including water that ends at an energy node.
        if (row.kind === 'Water') {
            return 'water';
        }

        // A flow originating from Electricity is yellow.
        if (isElectricityNode(row.source)) {
            return 'electricity';
        }

        return 'energy';
    }

    // nodeUnits: Map(label -> { ej: bool, water: bool }): whether a node has energy
    // and/or water flows, built in a single pass over the filtered rows.
    function getEnergyWaterNodeType(nodeLabel, nodeUnits) {
        // Named categories always take precedence.
        if (isLossNode(nodeLabel)) {
            return 'losses';
        }

        const info = nodeUnits.get(nodeLabel);

        // Nodes with only water flows are Water (e.g. Electricity Water Use).
        if (info?.water && !info.ej) {
            return 'water';
        }

        if (isElectricityNode(nodeLabel)) {
            return 'electricity';
        }

        // Default all other nodes to energy.
        return 'energy';
    }

    function getLinkColor(row, palette) {
        // Any flow ending in losses uses the losses gray, regardless of palette.
        // (energy-water already handles this via getEnergyWaterFlowType.)
        if (palette !== 'energy-water' && isLossNode(row.target)) {
            return colorWithAlpha(energyWaterPalette.losses, 0.35);
        }

        switch (palette) {
            case 'energy-water':
                return energyWaterPalette[getEnergyWaterFlowType(row)];

            case 'data':
                // Edge color straight from the parquet (keyed by originating fuel).
                if (row.link_color) {
                    return colorWithAlpha(row.link_color, 0.35);
                }
                // No parquet edge color (e.g. non-Energy diagrams): fall back to interpolated.
                // falls through

            case 'interpolated':
            default:
                if (row.source_color && row.target_color) {
                    return interpolateRgba(
                        row.source_color,
                        row.target_color,
                        0.35
                    );
                }

                return row.link_color || 'rgba(0,0,0,0.2)';
        }
    }

    // Memoize color math: the same (source, target) color pairs repeat across every frame.
    const interpolateCache = new Map();
    function interpolateRgba(sourceColor, targetColor, alpha = 0.35) {
        const key = `${sourceColor}|${targetColor}|${alpha}`;
        let cached = interpolateCache.get(key);
        if (cached === undefined) {
            cached = interpolateRgbaUncached(sourceColor, targetColor, alpha);
            interpolateCache.set(key, cached);
        }
        return cached;
    }

    function interpolateRgbaUncached(sourceColor, targetColor, alpha) {
        const s = parseColor(sourceColor);
        const t = parseColor(targetColor);
        const r = Math.round((s[0] + t[0]) / 2);
        const g = Math.round((s[1] + t[1]) / 2);
        const b = Math.round((s[2] + t[2]) / 2);
        return `rgba(${r}, ${g}, ${b}, ${alpha})`;
    }

    function handleStateClick(event, code) {
        const isMulti = event.shiftKey || event.ctrlKey || event.metaKey;

        if (isMulti) {
            if (selectedStates.includes(code)) {
                selectedStates = selectedStates.filter(s => s !== code);
            } else {
                selectedStates = [...selectedStates, code];
            }
        } else {
            // Normal click: clicking already selected only state deselects it; otherwise select only this state
            if (selectedStates.length === 1 && selectedStates[0] === code) {
                selectedStates = [];
            } else {
                selectedStates = [code];
            }
        }
    }

    function selectAllStates() {
        const all = [];
        stateGrid.forEach(row => {
            row.forEach(cell => {
                if (cell) all.push(cell);
            });
        });
        selectedStates = all;
    }

    function clearStates() {
        // Keep at least one default selected
        selectedStates = ['CA'];
    }

    function resetLayout() {
        // Re-render
        if (activeData) {
            initializeHybridSankey(activeData, selectedSSP, selectedRCP, selectedDiagram, selectedEnergyUnits, selectedWaterUnits, selectedStates, selectedDetailLevel, selectedColorPalette);
        }
    }

    // Generate Sankey frames by year and scenario
    function generateSankeyFrames(data, selectedSSP, selectedRCP, selectedDiagram, selectedEnergyUnits, selectedWaterUnits, currentSelectedStates, currentDetailLevel, selectedColorPalette) {
        const nodeTable = data.nodeTable;
        // Indexed lookup: only the selected states' rows for this scenario and level.
        const matchingRows = collectRows(data, selectedSSP, selectedRCP, currentSelectedStates);

        // Nodes missing from the node table (water-only names in the water diagram)
        // take the colour of their outflows, else of their inflows.
        const fallbackColor = new Map();
        for (const row of matchingRows) if (!fallbackColor.has(row.source)) fallbackColor.set(row.source, row.color);
        for (const row of matchingRows) if (!fallbackColor.has(row.target)) fallbackColor.set(row.target, row.color);
        const nodeColor = l => nodeTable?.get(l)?.color ?? fallbackColor.get(l) ?? null;

        const factor = { Energy: UNIT_FACTORS[selectedEnergyUnits], Water: UNIT_FACTORS[selectedWaterUnits] };
        const unitsOf = { Energy: selectedEnergyUnits, Water: selectedWaterUnits };

        // Sum flows across multiple selected states.
        // In 'data' mode, edges are additionally split by their parquet color so each
        // fuel keeps its own band.
        const splitByColor = selectedColorPalette === 'data';
        const aggregatedMap = new Map();
        matchingRows.forEach(row => {
            const key = splitByColor
                ? `${row.year}|||${row.source}|||${row.target}|||${row.color}`
                : `${row.year}|||${row.source}|||${row.target}`;
            const val = (parseFloat(row.value) || 0) * factor[row.diagram];
            if (!aggregatedMap.has(key)) {
                aggregatedMap.set(key, {
                    year: row.year,
                    source: row.source,
                    target: row.target,
                    kind: row.diagram,
                    source_color: nodeColor(row.source),
                    target_color: nodeColor(row.target),
                    link_color: splitByColor ? (row.color ?? null) : null,
                    source_key: splitByColor ? (row.source_key ?? null) : null,
                    source_position: row.source_position,
                    target_position: row.target_position,
                    value: val,
                    units: unitsOf[row.diagram]
                });
            } else {
                const existing = aggregatedMap.get(key);
                existing.value += val;
            }
        });
        const filteredData = Array.from(aggregatedMap.values());

        const years = [...new Set(filteredData.map(row => row.year))].sort((a, b) => a - b);
        const labels = new Set();
        const xCoords = [];
        const yCoords = [];
        const frames = [];

        // Single pass: unique labels, per-node unit types, and positive rows bucketed by year.
        const nodeUnits = new Map();
        const markNode = (label, ej, water) => {
            let info = nodeUnits.get(label);
            if (!info) nodeUnits.set(label, (info = { ej: false, water: false }));
            if (ej) info.ej = true;
            if (water) info.water = true;
        };
        const rowsByYear = new Map();
        filteredData.forEach(row => {
            labels.add(row.source);
            labels.add(row.target);
            const ej = row.kind === 'Energy';
            markNode(row.source, ej, !ej);
            markNode(row.target, ej, !ej);
            if (Number(row.value) > 0) {
                let list = rowsByYear.get(row.year);
                if (!list) rowsByYear.set(row.year, (list = []));
                list.push(row);
            }
        });

        // One fixed layout for every frame -> no node drift during animation
        let nodeX, nodeY;
        let labelsArray;
        try {
            const tLayout = performance.now();
            const layoutOpts = { padPx: NODE_PAD_PX, plotHeightPx: PLOT_HEIGHT_PX };
            const layoutRes = selectedDiagram === 'Energy'
                ? computeEnergyLayout([...labels], filteredData, nodeTable, currentDetailLevel, layoutOpts)
                : computeWaterLayout([...labels], filteredData,
                    selectedDiagram === 'Water' ? null : nodeTable, currentDetailLevel, layoutOpts);
            layoutWarnings = layoutRes.warnings ?? [];
            labelsArray = layoutRes.labels; // Use the canonical deterministically sorted label order!
            nodeX = layoutRes.x;
            nodeY = layoutRes.y;
            logTiming(`layout (${labels.size} nodes, ${filteredData.length} links)`, tLayout);

            layoutErrorMessage = '';
        } catch (err) {
            console.error('Sankey layout error:', err);
            layoutErrorMessage = err.message || 'Layout constraint conflict detected.';
            return { frames: [], labels: [...labels] };
        }

        const energyWaterNodeColors = labelsArray.map((label) => {
            const nodeType = getEnergyWaterNodeType(label, nodeUnits);
            return energyWaterPalette[nodeType];
        });

        const finalNodeY = nodeY;

        const pos = new Map(labelsArray.map((l, i) => [l, { x: nodeX[i], y: finalNodeY[i], c: energyWaterNodeColors[i] }]));

        // Node indices must be identical in every frame. Plotly's sankey renderer joins node
        // elements by index ("node_" + pointNumber) and animates each element's transform over a
        // hardcoded 500 ms, so if index i meant a different label in the previous year the node
        // slides across the canvas. Every frame therefore carries the full canonical label list;
        // Plotly skips nodes that have no links that year without renumbering the rest.
        const idx = new Map(labelsArray.map((l, i) => [l, i]));
        const baseNodeColors = selectedColorPalette === 'energy-water'
            ? labelsArray.map(l => pos.get(l).c)
            : labelsArray.map(l => nodeColor(l));
        years.forEach(year => {
            const yearData = rowsByYear.get(year) ?? [];
            const used = new Set(yearData.flatMap(row => [row.source, row.target]));
            // Plotly applies node.x / node.y positionally to the *compacted* node list (only the
            // nodes with links this year, in label order), not by pointNumber, so coordinates are
            // emitted for present nodes only while label/color/customdata stay full length.
            const presentLabels = labelsArray.filter(l => used.has(l));
            const nodeXs = presentLabels.map(l => nonZero(pos.get(l).x));
            const nodeYs = presentLabels.map(l => nonZero(pos.get(l).y));
            if (import.meta.env.DEV && presentLabels.length !== used.size) {
                console.warn(`Sankey ${year}: ${used.size - presentLabels.length} linked node(s) missing from the canonical label list`);
            }

            const sources = [];
            const targets = [];
            const values = [];
            const linkColors = [];
            const flowHoverLabels = [];
            const nodeFlows = new Map();
            const getNodeFlow = (label) => {
                let f = nodeFlows.get(label);
                if (!f) nodeFlows.set(label, (f = { in: new Map(), out: new Map() }));
                return f;
            };
            const nodeColors = baseNodeColors.slice();

            yearData.forEach(row => {
                const sIdx = idx.get(row.source);
                const tIdx = idx.get(row.target);
                sources.push(sIdx);
                targets.push(tIdx);
                values.push(parseFloat(row.value));
                linkColors.push(getLinkColor(row, selectedColorPalette));
                if (selectedColorPalette === 'interpolated') {
                    if (row.source_color) nodeColors[sIdx] = row.source_color;
                    if (row.target_color) nodeColors[tIdx] = row.target_color;
                }
                const v = displayValue(row);
                const units = row.units;
                flowHoverLabels.push({
                    value: formatWithUnits(v, units),
                    fuel: escapeHtml(row.source_key ?? '')
                });

                // Node totals: inputs aggregated per (units, source) so color-split edges merge.
                const tFlow = getNodeFlow(row.target);
                let bySource = tFlow.in.get(units);
                if (!bySource) tFlow.in.set(units, (bySource = new Map()));
                bySource.set(row.source, (bySource.get(row.source) ?? 0) + v);
                const sFlow = getNodeFlow(row.source);
                sFlow.out.set(units, (sFlow.out.get(units) ?? 0) + v);
            });
            const nodeHover = buildNodeHover(labelsArray, nodeFlows);

            frames.push({
                name: year,
                data: [{
                    type: "sankey",
                    arrangement: "perpendicular",
                    valueformat: '.3r',
                    orientation: "h",
                    node: {
                        pad: NODE_PAD_PX,
                        thickness: 20,
                        line: { color: "black", width: 0.5 },
                        label: labelsArray,
                        customdata: nodeHover,
                        hovertemplate: "<b>%{label}</b><br>%{customdata}<extra></extra>",
                        color: nodeColors,
                        x: nodeXs,
                        y: nodeYs
                    },
                    link: {
                        source: sources,
                        target: targets,
                        value: values,
                        color: linkColors,
                        customdata: flowHoverLabels,
                        hovertemplate: selectedColorPalette === 'data'
                            ? "%{source.label} → %{target.label}<br>Flow: %{customdata.value}<br>Fuel: %{customdata.fuel}<extra></extra>"
                            : "%{source.label} → %{target.label}<br>Flow: %{customdata.value}<extra></extra>"
                    }
                }]
            });
        });

        return { frames, labels: labelsArray };
    }

    async function loadParquetFile(fileName) {
        if (fileCache[fileName]) return fileCache[fileName];
        if (pendingFiles[fileName]) return pendingFiles[fileName];

        pendingFiles[fileName] = (async () => {
            const tFetch = performance.now();
            const response = await fetch(`${base}/${fileName}`);

            if (!response.ok) {
                throw new Error(`Failed to fetch parquet file (${fileName}): ${response.status}`);
            }

            const arrayBuffer = await response.arrayBuffer();
            logTiming(`fetch ${fileName} (${(arrayBuffer.byteLength / 1e6).toFixed(1)} MB)`, tFetch);

            // Decode only the columns we use (and that exist in this file).
            const tParse = performance.now();
            const metadata = parquetMetadata(arrayBuffer);
            const available = new Set(metadata.schema.slice(1).map(s => s.name));
            const columns = PARQUET_COLUMNS.filter(c => available.has(c));
            let parsedRows = [];

            await parquetRead({
                file: arrayBuffer,
                metadata,
                columns,
                rowFormat: 'object',
                onComplete: (data) => {
                    parsedRows = data;
                }
            });
            logTiming(`parse ${fileName} (${parsedRows.length} rows)`, tParse);

            const tIndex = performance.now();
            const fileIndex = buildRowIndex(parsedRows);
            logTiming(`index ${fileName} (${fileIndex.rowCount} rows kept)`, tIndex);

            fileCache = { ...fileCache, [fileName]: fileIndex };
            return fileIndex;
        })().finally(() => {
            delete pendingFiles[fileName];
        });

        return pendingFiles[fileName];
    }

    async function loadNodeTable(fileName) {
        if (!nodeTableCache[fileName]) {
            const rows = await fetchParquet(fileName);
            nodeTableCache = { ...nodeTableCache, [fileName]: buildNodeTable(rows) };
        }
        return nodeTableCache[fileName];
    }

    /**
     * One pass over parsed rows -> Map('ssp|rcp' -> Map(region -> rows[])).
     * Rows are kept by reference (no object copies). All row levels are kept
     * (e.g. l3.parquet contains level 3 and level 4 rows; both are needed for High).
     */
    function buildRowIndex(rows) {
        const index = new Map();
        const hotterCache = new Map();
        const keyCache = new Map();
        let rowCount = 0;

        for (let i = 0; i < rows.length; i++) {
            const r = rows[i];
            if (!r.source || !r.target || r.year == null || !r.region || !r.scenario) continue;

            let isHotter = hotterCache.get(r.scenario);
            if (isHotter === undefined) {
                isHotter = String(r.scenario).includes('hotter');
                hotterCache.set(r.scenario, isHotter);
            }
            if (!isHotter) continue;

            // Fallback for files without precomputed ssp/rcp columns.
            if (r.ssp == null || r.rcp == null) {
                const s = String(r.scenario);
                r.ssp = r.ssp ?? (s.match(sspRegex)?.[0] ?? null);
                r.rcp = r.rcp ?? (s.match(rcpRegex)?.[0] ?? null);
            }
            if (typeof r.year === 'bigint') r.year = Number(r.year);
            if (typeof r.level === 'bigint') r.level = Number(r.level);
            if (r.diagram == null) r.diagram = 'Energy';
            if (r.units == null) r.units = r.diagram === 'Water' ? 'km^3' : 'EJ';

            const rawKey = `${r.ssp}|${r.rcp}`;
            let key = keyCache.get(rawKey);
            if (key === undefined) {
                key = rawKey.toLowerCase();
                keyCache.set(rawKey, key);
            }

            let byRegion = index.get(key);
            if (!byRegion) index.set(key, (byRegion = new Map()));
            let list = byRegion.get(r.region);
            if (!list) byRegion.set(r.region, (list = []));
            list.push(r);
            rowCount++;
        }

        return { index, rowCount };
    }

    function datasetKey(diagram, level) {
        return `${diagram}|${level}`;
    }

    /** Active dataset = the indexed files for one diagram and level of detail. */
    function makeDataset(diagram, level) {
        const files = datasetFiles(diagram, level);
        if (files.some(f => !fileCache[f.file]) || !nodeTableCache[NODE_TABLE_FILE[diagram]]) return null;
        return {
            key: datasetKey(diagram, level),
            nodeTable: nodeTableCache[NODE_TABLE_FILE[diagram]],
            levels: files.map(f => ({ index: fileCache[f.file].index, level: f.level ?? null }))
        };
    }

    /** Rows for the selected scenario + states only (no full-dataset scan). */
    function collectRows(dataset, ssp, rcp, states) {
        const key = `${ssp}|${rcp}`.toLowerCase();
        const out = [];
        for (const lvl of dataset?.levels ?? []) {
            const byRegion = lvl.index.get(key);
            if (!byRegion) continue;
            for (const state of states) {
                const list = byRegion.get(state);
                if (!list) continue;
                for (let i = 0; i < list.length; i++) {
                    if (lvl.level == null || list[i].level === lvl.level) out.push(list[i]);
                }
            }
        }
        return out;
    }

    /** After the first render of a diagram, quietly load its other detail levels in idle time. */
    function schedulePrefetchOtherLevels(diagram) {
        if (prefetched.has(diagram) || typeof window === 'undefined') return;
        prefetched.add(diagram);
        const idle = window.requestIdleCallback
            ? (cb) => window.requestIdleCallback(cb, { timeout: 5000 })
            : (cb) => setTimeout(cb, 1500);
        const run = async () => {
            for (const { value } of detailLevels) {
                for (const { file } of datasetFiles(diagram, value)) {
                    if (fileCache[file] || pendingFiles[file]) continue;
                    try {
                        await loadParquetFile(file);
                    } catch (err) {
                        console.warn(`Prefetch of ${file} failed:`, err);
                    }
                    await new Promise(resolve => idle(resolve));
                }
            }
        };
        idle(run);
    }

    function renderCacheKey(selectedSSP, selectedRCP, selectedDiagram, selectedEnergyUnits, selectedWaterUnits, currentSelectedStates, currentDetailLevel, selectedColorPalette) {
        return [selectedDiagram, currentDetailLevel, selectedSSP, selectedRCP, [...currentSelectedStates].sort().join(','),
            selectedEnergyUnits, selectedWaterUnits, selectedColorPalette].join('|');
    }

    function scheduleRender(args) {
        clearTimeout(renderTimer);
        renderTimer = setTimeout(() => {
            renderTimer = null;
            initializeHybridSankey(...args);
        }, RENDER_DEBOUNCE_MS);
    }

    async function loadDataset(diagram, level) {
        const files = datasetFiles(diagram, level).map(f => f.file);
        const nodeFile = NODE_TABLE_FILE[diagram];
        if (files.some(f => !fileCache[f]) || !nodeTableCache[nodeFile]) {
            isLoadingData = true;
        }

        try {
            await Promise.all([...files.map(loadParquetFile), loadNodeTable(nodeFile)]);
        } catch (error) {
            console.error(`Error loading ${diagram} parquet files:`, error);
        } finally {
            isLoadingData = false;
        }
        // Only publish if the selection has not moved on while loading.
        if (diagram === selectedDiagram && String(level) === String(selectedDetailLevel)) {
            activeData = makeDataset(diagram, level);
        }
    }

    // Energy-water Sankey
    function initializeHybridSankey(data, selectedSSP, selectedRCP, selectedDiagram, selectedEnergyUnits, selectedWaterUnits, currentSelectedStates, currentDetailLevel, selectedColorPalette) {
        const tRender = performance.now();
        const cacheKey = renderCacheKey(selectedSSP, selectedRCP, selectedDiagram, selectedEnergyUnits, selectedWaterUnits, currentSelectedStates, currentDetailLevel, selectedColorPalette);
        let cached = frameCache.get(cacheKey);
        if (cached) {
            // LRU touch + restore side-effect state produced by generateSankeyFrames
            frameCache.delete(cacheKey);
            frameCache.set(cacheKey, cached);
            layoutWarnings = cached.warnings;
            layoutErrorMessage = '';
        } else {
            const result = generateSankeyFrames(data, selectedSSP, selectedRCP, selectedDiagram, selectedEnergyUnits, selectedWaterUnits, currentSelectedStates, currentDetailLevel, selectedColorPalette);
            cached = { ...result, warnings: layoutWarnings };
            if (result.frames && result.frames.length > 0) {
                frameCache.set(cacheKey, cached);
                if (frameCache.size > FRAME_CACHE_MAX) {
                    frameCache.delete(frameCache.keys().next().value);
                }
            }
            logTiming(`build frames [${cacheKey}]`, tRender);
        }
        // Plotly mutates node coordinates when they are dragged; preserve cached defaults.
        const frames = structuredClone(cached.frames);
        const { labels } = cached;
        if (!frames || frames.length === 0) return;

        let activeIndex = 0;
        if (currentSelectedYear != null) {
            const foundIndex = frames.findIndex(f => String(f.name) === String(currentSelectedYear));
            if (foundIndex !== -1) {
                activeIndex = foundIndex;
            }
        }
        currentSelectedYear = frames[activeIndex].name;
        const initialFrame = frames[activeIndex];

        const stateLabel = currentSelectedStates.length === 1 
            ? currentSelectedStates[0] 
            : `${currentSelectedStates.length} Selected States (${currentSelectedStates.join(', ')})`;

        const detailName = (detailLevels.find(d => d.value === currentDetailLevel) || {}).label || currentDetailLevel;
        
        const CONTROLS_Y = -0.01;  // paper units below the plot
        const MARGIN_B = 70;

        const regionName = currentSelectedStates.length === 1 ? currentSelectedStates[0] : 'Selected Region';
        const unitsNote = selectedDiagram === 'Energy'
            ? energyUnitMapping[selectedEnergyUnits]
            : selectedDiagram === 'Water'
                ? waterUnitMapping[selectedWaterUnits]
                : `energy in ${energyUnitMapping[selectedEnergyUnits]}, water in ${waterUnitMapping[selectedWaterUnits]}`;

        const layout = {
            autosize: true,
            height: PLOT_HEIGHT_PX + 100 + MARGIN_B,
            margin: { t: 100, b: MARGIN_B, l: 20, r: 20 },
            title: `${diagramMapping[selectedDiagram]} Sankey Diagram for ${regionName}`,
            font: { size: 14 },
            // The sankey trace is not animatable in Plotly, so `transition` is ignored and only
            // `redraw: true` has an effect: each step is a full Plotly.redraw, with the node
            // movement coming from the renderer's own hardcoded 500 ms d3 transition.
            sliders: [{
                steps: frames.map(frame => ({
                    method: "animate",
                    label: frame.name,
                    args: [[frame.name], {
                        mode: "next",
                        frame: { duration: 1200, redraw: true },
                        transition: {
                            duration: 600,
                            easing: "cubic-in-out"
                        }
                    }]
                })),
                active: activeIndex,

                // Place the bar in the lower margin.
                x: 0.1,
                xanchor: "left",
                len: .85,
                y: CONTROLS_Y,
                yanchor: "top",

                currentvalue: {
                    prefix: "Year: ",
                    font: { size: 16, color: "#666" }
                },
                pad: { t: 0, b: 0 }
            }],
            updatemenus: [{
                type: "buttons",
                active: -1,              // start paused, so the first click plays
                direction: "right",
                x: 0.07,
                xanchor: "right",
                y: CONTROLS_Y - .05,
                yanchor: "top",
                pad: { t: 0, r: 6 },
                buttons: [{
                    label: "▶ / ❚❚",
                    method: "animate",
                    // 1st click: play
                    args: [null, {
                        frame: { duration: 1200, redraw: true },
                        fromcurrent: true,
                        mode: "next",
                        transition: { duration: 600 }
                    }],
                    // 2nd click: pause
                    args2: [[null], {
                        mode: "immediate",
                        frame: { duration: 0, redraw: false },
                        transition: { duration: 0 }
                    }]
                }]
            }],
            annotations: [
                {
                    text: `${rcpShortName[selectedRCP]}_${sspShortName[selectedSSP]} | States: ${stateLabel} | Level of Detail: ${detailName}<br>Units: ${unitsNote}`,
                    x: 0.5,
                    y: 1.05,
                    xref: "paper",
                    yref: "paper",
                    showarrow: false,
                    font: {
                        size: 14,
                        color: "gray"
                    },
                    align: "center"
                }
            ],
        };

        const thisRender = ++renderCounter;
        const targetElement = document.getElementById("hybridSankeyDiagram");
        if (!targetElement) return;
        lastFigure = { frames, layout, title: layout.title, regionName };

        // Only the year slider and play button should animate. Any other change (scenario,
        // states, units, level, palette, diagram) yields a different node list and layout
        // Plotly.purge drops the event listeners, so the flags below let them be 
        // re-attached after this render.
        if (lastRenderKey !== cacheKey && targetElement._fullLayout) {
            Plotly.purge(targetElement);
            targetElement._hasSliderChangeListener = false;
            targetElement._hasPlayToggleListener = false;
            targetElement._hasDragFixListener = false;
        }
        lastRenderKey = cacheKey;

        // One call with frames included: replaces old frames (no accumulation) and avoids a
        // second pass through Plotly.addFrames.
        const tPlotly = performance.now();
        Plotly.react(targetElement, {
            data: structuredClone(initialFrame.data),
            layout,
            frames,
            config: { responsive: true }
        })
            .then(() => {
                logTiming('Plotly.react', tPlotly);
                if (thisRender === renderCounter) {
                    schedulePrefetchOtherLevels(selectedDiagram);
                }
                if (thisRender === renderCounter) {
                    if (targetElement.on && !targetElement._hasSliderChangeListener) {
                        targetElement._hasSliderChangeListener = true;
                        targetElement.on('plotly_sliderchange', e => {
                            if (e && e.step && e.step.label != null) {
                                currentSelectedYear = e.step.label;
                            }
                        });
                        // Track the year while playing, so option changes, shared links and
                        // image exports use the year on screen. Fires synchronously before 
                        // Plotly's (async) redraw of the frame.
                        targetElement.on('plotly_animatingframe', e => {
                            suppressLinkFade(targetElement);
                            if (e && e.name != null) currentSelectedYear = e.name;
                        });
                    }

                    if (targetElement.on && !targetElement._hasDragFixListener) {
                        targetElement._hasDragFixListener = true;

                        // After a drag, Plotly writes every node's center back to node.x / node.y
                        // and redraws. In alignment=perpendicular it clamps the dragged center with
                        // Math.max(0, ...), so a node dropped above the top edge is persisted with
                        // y === 0. Plotly then treats 0 as "no position" for that node and d3-sankey 
                        // places it. Re-issue the restyle with zeros replaced.
                        targetElement.on('plotly_restyle', e => {
                            const [update, traces] = Array.isArray(e) ? e : [];
                            const xs = update?.['node.x']?.[0];
                            const ys = update?.['node.y']?.[0];
                            if (!Array.isArray(xs) || !Array.isArray(ys)) return;
                            if (!xs.some(v => v <= 0) && !ys.some(v => v <= 0)) return;
                            suppressLinkFade(targetElement);
                            Plotly.restyle(targetElement, {
                                'node.x': [xs.map(nonZero)],
                                'node.y': [ys.map(nonZero)]
                            }, traces).catch(err => console.error('Drag position fix failed:', err));
                        });
                    }

                    if (targetElement.on && !targetElement._hasPlayToggleListener) {
                        targetElement._hasPlayToggleListener = true;

                        // Animation finished (last year played, or slider jump): reset toggle to "paused".
                        // A changed label width can move the auto margin and force a full re-plot,
                        // so suppress the link fade for that case too.
                        targetElement.on('plotly_animated', () => {
                            suppressLinkFade(targetElement);
                            Plotly.relayout(targetElement, {
                                'updatemenus[0].active': -1,
                                'updatemenus[0].buttons[0].label': '▶ Play'   // optional
                            });
                        });

                        // Optional: switch the label when the button is clicked
                        targetElement.on('plotly_buttonclicked', () => {
                            const playing = targetElement.layout.updatemenus[0].active === 0;
                            suppressLinkFade(targetElement);
                            Plotly.relayout(targetElement, {
                                'updatemenus[0].buttons[0].label': playing ? '❚❚ Pause' : '▶ Play'
                            });
                        });
                    }
                }
            })
            .catch(err => {
                console.error("Plotly render error:", err);
            });
    }

    // Load (or switch to) the files for the selected diagram and level of detail.
    $: if (browser && activeData?.key !== datasetKey(selectedDiagram, selectedDetailLevel)) {
        activeData = makeDataset(selectedDiagram, selectedDetailLevel);
        if (!activeData) loadDataset(selectedDiagram, selectedDetailLevel);
    }

    $: if (
        activeData &&
        activeData.key === datasetKey(selectedDiagram, selectedDetailLevel) &&
        selectedStates.length > 0 &&
        selectedSSP &&
        selectedRCP &&
        selectedEnergyUnits &&
        selectedWaterUnits
    ) {
        // Debounced: rapid shift-clicks / option changes coalesce into one render.
        const renderArgs = [
            activeData,
            selectedSSP,
            selectedRCP,
            selectedDiagram,
            selectedEnergyUnits,
            selectedWaterUnits,
            selectedStates,
            selectedDetailLevel,
            selectedColorPalette
        ];
        scheduleRender(renderArgs);
    }

    // ---- Image export ----
    // Exports the frame for the year on screen, without the slider and play button,
    // and with the year in the title so the image stands on its own.
    let lastFigure = null;
    let isExporting = false;

    async function downloadImage(format) {
        const el = document.getElementById('hybridSankeyDiagram');
        if (!lastFigure || !el || isExporting) return;
        const { frames, layout, title, regionName } = lastFigure;
        const frame = frames.find(f => String(f.name) === String(currentSelectedYear)) ?? frames[0];
        const width = el.clientWidth || 1200;
        const height = PLOT_HEIGHT_PX + 130;
        const figure = {
            data: frame.data,
            layout: {
                ...layout,
                title: `${title}, ${frame.name}`,
                sliders: [],
                updatemenus: [],
                margin: { ...layout.margin, b: 30 },
                height,
                width,
                paper_bgcolor: 'white'
            }
        };
        const scenario = `${rcpShortName[selectedRCP]}_${sspShortName[selectedSSP]}`;
        const filename = ['VIEWS', diagramParam[selectedDiagram], regionName.replace(/\s+/g, '-'), scenario, frame.name].join('_');
        isExporting = true;
        try {
            const dataUrl = await Plotly.toImage(figure, { format, width, height, scale: format === 'png' ? 2 : 1 });
            const link = document.createElement('a');
            link.href = dataUrl;
            link.download = `${filename}.${format}`;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        } catch (err) {
            console.error('Image export failed:', err);
        } finally {
            isExporting = false;
        }
    }

    function downloadCSV(data, selectedSSP, selectedRCP, selectedEnergyUnits, selectedWaterUnits, currentSelectedStates) {
        if (!data) return;

        // `data` holds only the files for the active diagram and level of detail
        // (e.g. High energy = l3.parquet, which holds both level 3 and level 4 rows).
        const factor = { Energy: UNIT_FACTORS[selectedEnergyUnits], Water: UNIT_FACTORS[selectedWaterUnits] };
        const unitsOf = { Energy: selectedEnergyUnits, Water: selectedWaterUnits };
        const filteredData = collectRows(data, selectedSSP, selectedRCP, currentSelectedStates)
            .map(r => ({ ...r, value: Number(r.value) * factor[r.diagram], units: unitsOf[r.diagram] }));
        const columnsToDownload = ["rcp", "ssp", "region", "year", "source", "target", "level", "units", "diagram", "value"];

        const columnNames = { rcp: 'future_weather_and_ghg_emissions_constraints', ssp: 'population_gdp_growth' };
        const valueMaps = { rcp: weatherEmissionsDownloadMapping, ssp: sspMapping };
        const selectedData = filteredData.map(item => {
            let filteredItem = {};
            columnsToDownload.forEach(key => {
                filteredItem[columnNames[key] ?? key] = valueMaps[key]?.[item[key]] ?? item[key];
            });
            return filteredItem;
        });

        const csv = Papa.unparse(selectedData);
        const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
        const url = URL.createObjectURL(blob);
        
        const link = document.createElement("a");
        link.setAttribute("href", url);
        link.setAttribute("download", "sankey_data_download.csv");
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        URL.revokeObjectURL(url);
    }
</script>

<div class="flex flex-row w-screen">

    <div id='scenarioSelectionBar'
    class="sticky top-0 flex h-full w-full max-w-[24rem] p-5 pb-8 flex-col rounded-xl bg-white bg-clip-border text-gray-700 border-2 drop-shadow-xl overflow-y-auto max-h-screen">
    <div class="p-2 mb-2">
        <div class="flex items-center">
            <h5 class="block font-sans text-xl antialiased font-semibold leading-snug tracking-normal text-blue-gray-900">
            Scenario Selection 
            </h5>
        </div>
    </div>
    
    <div class="flex flex-col gap-2 mb-4 font-sans text-base font-normal text-blue-gray-700">
            <div class="flex items-center justify-between">
                <span class="font-semibold text-sm text-gray-700">Select States ({selectedStates.length}):</span>
                <div class="flex gap-2 text-xs">
                    <button type="button" on:click={selectAllStates} class="text-blue-600 hover:underline">All</button>
                    <span>|</span>
                    <button type="button" on:click={clearStates} class="text-blue-600 hover:underline">Reset</button>
                </div>
            </div>

            <!-- United States map click-box grid -->
            <div class="grid grid-cols-11 gap-1 p-2 bg-gray-50 border border-gray-200 rounded-lg select-none">
                {#each stateGrid as row}
                    {#each row as cell}
                        {#if cell}
                            <button
                                type="button"
                                class="h-6 text-[10px] font-bold rounded flex items-center justify-center transition-colors border {selectedStates.includes(cell) ? 'bg-blue-600 text-white border-blue-700 shadow-sm' : 'bg-white text-gray-700 border-gray-300 hover:bg-blue-100'}"
                                title={cell}
                                on:click={(event) => handleStateClick(event, cell)}>
                                {cell}
                            </button>
                        {:else}
                            <div class="h-6"></div>
                        {/if}
                    {/each}
                {/each}
            </div>
            <p class="text-xs text-gray-500 italic">Click a state to select/deselect. Shift-click or Ctrl-click to select multiple.</p>
        </div>

        <div class="flex flex-col gap-2 mb-6 font-sans text-base font-normal text-blue-gray-700">
            <span class="font-semibold text-sm text-gray-700">Level of Detail:</span>
            <div class="flex flex-row gap-4 pt-1">
                {#each detailLevels as lvl}
                    <div class="flex items-center gap-1">
                        <input type="radio" id={'detail-level-' + lvl.value} name="detailLevels" value={lvl.value} bind:group={selectedDetailLevel}/>
                        <label for={'detail-level-' + lvl.value}>{lvl.label}</label>
                    </div>
                {/each}
            </div>
        </div>

    <nav class="flex min-w-[240px] flex-col gap-3 mb-2 font-sans text-base font-normal text-blue-gray-700">
        <div role="contentinfo"
        class="flex items-center w-full p-3 leading-tight transition-all rounded-lg outline-none text-start hover:bg-blue-gray-50 hover:bg-opacity-80 hover:text-blue-gray-900 focus:bg-blue-gray-50 focus:bg-opacity-80 focus:text-blue-gray-900 active:bg-blue-gray-50 active:bg-opacity-80 active:text-blue-gray-900">
            <div class="grid mr-4 place-items-center">
                <Icon icon="material-symbols:partly-cloudy-day-outline" style="font-size: 30px" />
            </div>
            <div class="group flex relative">
                <span>Future Weather and GHG Emissions Constraints</span> 
            </div>
        </div>
        <div class="flex leading-normal pl-16 font-light bg-[#FFFFFF] items-center gap-8 text-[#000000]">
            <fieldset>
                <div class="flex flex-col gap-1">
                {#each rcps as r}
                <div>
                    <input type="radio" id={r} name="rcps" value={r} bind:group={selectedRCP}/>
                    <label for={r}>{rcpMapping[r]}; {rcpEmissionsMapping[r]}</label>
                </div>
                {/each}
                </div>
            </fieldset>
        </div>

        <div role="contentinfo"
        class="flex items-center w-full p-3 leading-tight transition-all rounded-lg outline-none text-start hover:bg-blue-gray-50 hover:bg-opacity-80 hover:text-blue-gray-900 focus:bg-blue-gray-50 focus:bg-opacity-80 focus:text-blue-gray-900 active:bg-blue-gray-50 active:bg-opacity-80 active:text-blue-gray-900">
            <div class="grid mr-4 place-items-center">
                <Icon icon="ix:user-management" style="font-size: 30px" />
            </div>
            <div class="group flex relative">
                <span>Population & GDP Growth</span> 
            </div>
        </div>

        <div class="flex leading-normal pl-16 font-light bg-[#FFFFFF] items-center gap-8 text-[#000000]">
            <fieldset>
                <div class="flex flex-col gap-1">
                {#each ssps as s}
                <div>
                    <input type="radio" id={s} name="ssps" value={s} bind:group={selectedSSP}/>
                    <label for={s}>{sspMapping[s]}</label>
                </div>
                {/each}
                </div>
            </fieldset>
        </div>
    </nav>

    <div class="pt-4 ">
        <h5 class="block font-sans text-xl antialiased font-semibold tracking-normal text-blue-gray-900">
        Visualization Options
        </h5>
    </div>
    <nav class="flex min-w-[240px] flex-col font-sans text-base font-normal text-blue-gray-700">
        <button type="button"
        on:click={() => toggleSection('palette')}
        aria-expanded={expandedSections.palette}
        aria-controls="section-palette"
        class="flex items-center w-full p-3 leading-tight transition-all rounded-lg outline-none text-start cursor-pointer hover:bg-blue-gray-50 hover:bg-opacity-80 hover:text-blue-gray-900 focus:bg-blue-gray-50 focus:bg-opacity-80 focus:text-blue-gray-900 active:bg-blue-gray-50 active:bg-opacity-80 active:text-blue-gray-900">
            <div class="grid mr-4 place-items-center">
                <Icon icon="tabler:palette" style="font-size: 25px" />
            </div>
            <div class="flex flex-col items-start flex-1 min-w-0">
                <span>Color Palette</span>
                {#if !expandedSections.palette}
                    <span class="text-xs text-gray-500 truncate">{paletteLabel}</span>
                {/if}
            </div>
            <Icon icon={expandedSections.palette ? 'tabler:chevron-up' : 'tabler:chevron-down'} class="ml-auto text-lg" />
        </button>
        {#if expandedSections.palette}
        <div id="section-palette" transition:slide={{ duration: 200 }} class="flex leading-normal ml-8 pl-7 pb-2 font-light bg-[#FFFFFF] items-center gap-8 text-[#000000]">
            <fieldset class="flex flex-col gap-2 text-gray-800">
                {#each colorPalettes as palette}
                    <div class="flex items-center gap-2">
                        <input
                            type="radio"
                            id={'palette-' + palette.value}
                            name="colorPalette"
                            value={palette.value}
                            bind:group={selectedColorPalette}
                        />
                        <label for={'palette-' + palette.value}>{palette.label}</label>
                    </div>
                {/each}
            </fieldset>
        </div>
        {/if}
    </nav>

    <nav class="flex min-w-[240px] flex-col font-sans text-base font-normal text-blue-gray-700">
        <button type="button"
        on:click={() => toggleSection('flows')}
        aria-expanded={expandedSections.flows}
        aria-controls="section-flows"
        class="flex items-center w-full p-3 leading-tight transition-all rounded-lg outline-none text-start cursor-pointer hover:bg-blue-gray-50 hover:bg-opacity-80 hover:text-blue-gray-900 focus:bg-blue-gray-50 focus:bg-opacity-80 focus:text-blue-gray-900 active:bg-blue-gray-50 active:bg-opacity-80 active:text-blue-gray-900">
            <div class="grid mr-4 place-items-center">
                <Icon icon="tabler:mist" style="font-size: 25px" />
            </div>
            <div class="flex flex-col items-start flex-1 min-w-0">
                <span>Show flows for</span>
                {#if !expandedSections.flows}
                    <span class="text-xs text-gray-500 truncate">{diagramLabel}</span>
                {/if}
            </div>
            <Icon icon={expandedSections.flows ? 'tabler:chevron-up' : 'tabler:chevron-down'} class="ml-auto text-lg" />
        </button>

        {#if expandedSections.flows}
        <div id="section-flows" transition:slide={{ duration: 200 }} class="flex leading-normal ml-8 pl-7 pb-2 font-light bg-[#FFFFFF] items-center gap-8 text-[#000000]">
            <fieldset>
                <div class="flex flex-col gap-2">
                {#each diagrams as s}
                <div>
                    <input type="radio" id={s} name="diagram" value={s} bind:group={selectedDiagram}/>
                    <label for={s}>{s}</label>
                </div>
                {/each}
                </div>
            </fieldset>
        </div>
        {/if}
    </nav>

    <nav class="flex min-w-[240px] flex-col font-sans text-base font-normal text-blue-gray-700">
        <button type="button"
        on:click={() => toggleSection('waterUnits')}
        aria-expanded={expandedSections.waterUnits}
        aria-controls="section-waterUnits"
        class="flex items-center w-full p-3 leading-tight transition-all rounded-lg outline-none text-start cursor-pointer hover:bg-blue-gray-50 hover:bg-opacity-80 hover:text-blue-gray-900 focus:bg-blue-gray-50 focus:bg-opacity-80 focus:text-blue-gray-900 active:bg-blue-gray-50 active:bg-opacity-80 active:text-blue-gray-900">
            <div class="grid mr-4 place-items-center">
                <Icon icon="lets-icons:water" style="font-size: 25px" />
            </div>
            <div class="flex flex-col items-start flex-1 min-w-0">
                <span>Select Water Units</span>
                {#if !expandedSections.waterUnits}
                    <span class="text-xs text-gray-500 truncate">{waterUnitLabel}</span>
                {/if}
            </div>
            <Icon icon={expandedSections.waterUnits ? 'tabler:chevron-up' : 'tabler:chevron-down'} class="ml-auto text-lg" />
        </button>

        {#if expandedSections.waterUnits}
        <div id="section-waterUnits" transition:slide={{ duration: 200 }} class="flex leading-normal ml-8 pl-7 pb-2 font-light bg-[#FFFFFF] items-center gap-8 text-[#000000]">
            <fieldset>
                <div class="flex flex-col gap-2">
                {#each water_units as s}
                <div>
                    <input type="radio" id={s} name="waterUnits" value={s} bind:group={selectedWaterUnits}/>
                    <label for={s}>{waterUnitMapping[s]}</label>
                </div>
                {/each}
                </div>
            </fieldset>
        </div>
        {/if}
    </nav>
    
    <nav class="flex min-w-[240px] flex-col font-sans text-base font-normal text-blue-gray-700">
        <button type="button"
        on:click={() => toggleSection('energyUnits')}
        aria-expanded={expandedSections.energyUnits}
        aria-controls="section-energyUnits"
        class="flex items-center w-full p-3 leading-tight transition-all rounded-lg outline-none text-start cursor-pointer hover:bg-blue-gray-50 hover:bg-opacity-80 hover:text-blue-gray-900 focus:bg-blue-gray-50 focus:bg-opacity-80 focus:text-blue-gray-900 active:bg-blue-gray-50 active:bg-opacity-80 active:text-blue-gray-900">
            <div class="grid mr-4 place-items-center">
                <Icon icon="nimbus:fire" style="font-size: 25px" />
            </div>
            <div class="flex flex-col items-start flex-1 min-w-0">
                <span>Select Energy Units</span>
                {#if !expandedSections.energyUnits}
                    <span class="text-xs text-gray-500 truncate">{energyUnitLabel}</span>
                {/if}
            </div>
            <Icon icon={expandedSections.energyUnits ? 'tabler:chevron-up' : 'tabler:chevron-down'} class="ml-auto text-lg" />
        </button>

        {#if expandedSections.energyUnits}
        <div id="section-energyUnits" transition:slide={{ duration: 200 }} class="flex leading-normal ml-8 pl-7 pb-2 font-light bg-[#FFFFFF] items-center gap-8 text-[#000000]">
            <fieldset>
                <div class="flex flex-col gap-2">
                {#each energy_units as s}
                <div>
                    <input type="radio" id={s} name="energyUnits" value={s} bind:group={selectedEnergyUnits}/>
                    <label for={s}>{energyUnitMapping[s]}</label>
                </div>
                {/each}
                </div>
            </fieldset>
        </div>
        {/if}

        <div class="pt-6 flex flex-col gap-3">
            <button on:click={resetLayout} type="button" class="bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-300 font-semibold py-2 px-4 rounded inline-flex items-center justify-center">
                <Icon icon="tabler:restore" class="mr-2 text-lg" />
                <span>Reset Layout</span>
            </button>

            <button on:click={() => downloadCSV(activeData, selectedSSP, selectedRCP, selectedEnergyUnits, selectedWaterUnits, selectedStates)} class="bg-gray-200 hover:bg-gray-400 text-gray-800 font-bold py-2 px-4 rounded inline-flex items-center">
                <svg class="fill-current w-4 h-4 mr-2" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20"><path d="M13 8V2H7v6H2l8 8 8-8h-5zM0 18h20v2H0v-2z"/></svg>
                <span>Download Selected Data</span>
            </button>

            <div class="grid grid-cols-2 gap-2">
                <button on:click={() => downloadImage('png')} disabled={!lastFigure || isExporting} type="button" title="Download the diagram for the year shown as a PNG image" class="bg-white hover:bg-gray-100 text-gray-800 border border-gray-300 font-semibold py-2 px-3 rounded inline-flex items-center justify-center disabled:opacity-50">
                    <Icon icon="tabler:photo-down" class="mr-2 text-lg" />
                    <span>PNG</span>
                </button>
                <button on:click={() => downloadImage('svg')} disabled={!lastFigure || isExporting} type="button" title="Download the diagram for the year shown as an SVG (vector) image" class="bg-white hover:bg-gray-100 text-gray-800 border border-gray-300 font-semibold py-2 px-3 rounded inline-flex items-center justify-center disabled:opacity-50">
                    <Icon icon="tabler:vector" class="mr-2 text-lg" />
                    <span>SVG</span>
                </button>
            </div>

            <button on:click={copyShareLink} type="button" title="Copy a link that reopens the dashboard with these selections" class="bg-white hover:bg-gray-100 text-gray-800 border border-gray-300 font-semibold py-2 px-4 rounded inline-flex items-center justify-center">
                <Icon icon={linkCopied ? 'tabler:check' : 'tabler:link'} class="mr-2 text-lg" />
                <span>{linkCopied ? 'Link copied' : 'Copy Link to This View'}</span>
            </button>
        </div>
    </nav>

    </div>

    <!-- Sankey placement -->
    <div id="sankeyWrapper" class="h-full w-full min-h-[800px] flex flex-col items-stretch flex-1 m-0 p-0">
        {#if layoutErrorMessage}
            <div class="m-8 p-6 bg-red-50 border border-red-300 rounded-lg text-red-800">
                <h3 class="text-lg font-bold mb-2">Layout Configuration Error</h3>
                <p class="mb-4">The selected filters produced conflicting semantic layout constraints:</p>
                <pre class="bg-white p-3 border border-red-200 rounded text-xs overflow-x-auto whitespace-pre-wrap">{layoutErrorMessage}</pre>
                <button on:click={resetLayout} class="mt-4 px-4 py-2 bg-red-600 text-white rounded font-medium hover:bg-red-700">
                    Retry Default Layout
                </button>
            </div>
        {:else if isLoadingData}
            <div class="flex items-center justify-center min-h-[800px]">
                <p class="text-xl text-gray-600">Loading {diagramMapping[selectedDiagram]} data...</p>
            </div>
        {/if}
        <div id="hybridSankeyDiagram"
             class="w-full min-h-[770px] m-0 p-0"
             class:invisible={isLoadingData || layoutErrorMessage}></div>
        {#if !isLoadingData && !layoutErrorMessage}
            <p class="mt-1 mb-4 flex items-center justify-center gap-1.5 text-xs italic text-gray-500">
                <Icon icon="tabler:arrows-move" class="text-sm shrink-0" />
                <span>Tip: Click and drag any node to reposition it. Use <strong>Reset Layout</strong> in the sidebar to restore default positions.</span>
            </p>
        {/if}
    </div>

</div>
