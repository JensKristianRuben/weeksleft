<script lang="ts">
    import { fade, fly } from 'svelte/transition';

    const expectedYearsMap = new Map([
        [64, { male: 70.3, female: 74.6 }],
        [63, { male: 70.1, female: 74.7 }],
        [62, { male: 70.3, female: 74.9 }],
        [61, { male: 70.6, female: 75.4 }],
        [60, { male: 70.7, female: 75.6 }],
        [59, { male: 70.8, female: 75.7 }],
        [58, { male: 70.7, female: 75.9 }],
        [57, { male: 70.7, female: 76.1 }],
        [56, { male: 70.8, female: 76.3 }],
        [55, { male: 70.8, female: 76.6 }],
        [54, { male: 71.1, female: 76.8 }],
        [53, { male: 71.1, female: 76.8 }],
        [52, { male: 71.2, female: 77.1 }],
        [51, { male: 71.5, female: 77.5 }],
        [50, { male: 71.3, female: 77.4 }],
        [49, { male: 71.2, female: 77.3 }],
        [48, { male: 71.1, female: 77.2 }],
        [47, { male: 71.4, female: 77.4 }],
        [46, { male: 71.5, female: 77.5 }],
        [45, { male: 71.5, female: 77.5 }],
        [44, { male: 71.6, female: 77.5 }],
        [43, { male: 71.6, female: 77.5 }],
        [42, { male: 71.8, female: 77.6 }],
        [41, { male: 71.8, female: 77.7 }],
        [40, { male: 72.0, female: 77.7 }],
        [39, { male: 72.0, female: 77.7 }],
        [38, { male: 72.2, female: 77.8 }],
        [37, { male: 72.5, female: 77.9 }],
        [36, { male: 72.5, female: 77.8 }],
        [35, { male: 72.6, female: 77.9 }],
        [34, { male: 72.7, female: 77.9 }],
        [33, { male: 72.9, female: 78.0 }],
        [32, { male: 73.3, female: 78.4 }],
        [31, { male: 73.7, female: 78.7 }],
        [30, { male: 74.0, female: 78.8 }],
        [29, { male: 74.3, female: 79.0 }],
        [28, { male: 74.5, female: 79.2 }],
        [27, { male: 74.7, female: 79.2 }],
        [26, { male: 74.9, female: 79.5 }],
        [25, { male: 75.2, female: 79.9 }],
        [24, { male: 75.6, female: 80.2 }],
        [23, { male: 75.9, female: 80.4 }],
        [22, { male: 75.9, female: 80.5 }],
        [21, { male: 76.3, female: 80.7 }],
        [20, { male: 76.5, female: 80.8 }],
        [19, { male: 77.1, female: 81.2 }],
        [18, { male: 77.3, female: 81.6 }],
        [17, { male: 77.9, female: 81.9 }],
        [16, { male: 78.0, female: 82.0 }],
        [15, { male: 78.5, female: 82.7 }],
        [14, { male: 78.6, female: 82.5 }],
        [13, { male: 78.8, female: 82.8 }],
        [12, { male: 79.0, female: 82.9 }],
        [11, { male: 79.0, female: 82.9 }],
        [10, { male: 79.3, female: 83.2 }],
        [9, { male: 79.5, female: 83.6 }],
        [8, { male: 79.6, female: 83.4 }],
        [7, { male: 79.4, female: 83.1 }],
        [6, { male: 79.6, female: 83.4 }],
        [5, { male: 79.4, female: 83.1 }],
        [4, { male: 79.6, female: 83.4 }]
    ]);

    const MIN_AGE = 4;
    const MAX_AGE = 64;

    let age = $state(25);
    let gender = $state<'male' | 'female'>('male');
    let hasCalculated = $state(false);
    let animatedLivedWeeks = $state(0);

    // Strictly enforce age limits reactively
    $effect(() => {
        if (age > MAX_AGE) age = MAX_AGE;
    });

    const WEEKS_IN_YEAR = 52.1775;

    const data = $derived.by(() => {
        const entry = expectedYearsMap.get(Math.floor(age)) || { male: 75, female: 80 };
        const totalExpectedYears = gender === 'male' ? entry.male : entry.female;
        
        // Calculate progress in current year
        const now = new Date();
        const startOfYear = new Date(now.getFullYear(), 0, 1);
        const diffInMs = now.getTime() - startOfYear.getTime();
        const weeksPassedThisYear = diffInMs / (1000 * 60 * 60 * 24 * 7);
        
        const totalExpectedWeeks = Math.floor(totalExpectedYears * WEEKS_IN_YEAR);
        const livedWeeks = Math.floor((age * WEEKS_IN_YEAR) + weeksPassedThisYear);
        const remainingWeeks = Math.max(0, totalExpectedWeeks - livedWeeks);

        return {
            totalExpectedWeeks,
            livedWeeks,
            remainingWeeks,
            totalExpectedYears
        };
    });

    function calculate() {
        if (age < MIN_AGE) age = MIN_AGE;
        if (age > MAX_AGE) age = MAX_AGE;

        hasCalculated = true;
        animatedLivedWeeks = 0;
        
        const duration = 4000; // Slower animation (4 seconds)
        const start = performance.now();
        const target = data.livedWeeks;

        function step(timestamp: number) {
            const progress = Math.min((timestamp - start) / duration, 1);
            // Even smoother easing
            const easedProgress = 1 - Math.pow(1 - progress, 4);
            animatedLivedWeeks = Math.floor(easedProgress * target);
            if (progress < 1) {
                requestAnimationFrame(step);
            }
        }
        requestAnimationFrame(step);
    }

    function reset() {
        hasCalculated = false;
    }
</script>

<main class="min-h-screen bg-white text-slate-900 overflow-x-hidden selection:bg-indigo-100">
    <!-- Centered Entry / Minimal Header -->
    <header class="fixed inset-0 z-50 flex flex-col items-center justify-center p-4 transition-all duration-1000 ease-in-out {!hasCalculated ? 'bg-white' : 'bg-white/90 backdrop-blur-md border-b border-slate-100 h-16 sm:h-20 bottom-auto pointer-events-none'}">
        <div class="max-w-[2400px] w-full mx-auto flex flex-col items-center justify-center gap-6 sm:gap-8 px-2 transition-all duration-1000 {!hasCalculated ? '' : 'flex-row justify-between h-full pointer-events-auto'}">
            
            <div class="flex flex-col items-center {!hasCalculated ? 'text-center' : 'md:items-start'} transition-all duration-1000">
                <h1 class="font-black tracking-tighter uppercase italic transition-all duration-1000 {!hasCalculated ? 'text-4xl sm:text-8xl mb-4' : 'text-lg sm:text-xl'} text-slate-900">
                    Weeks Left
                </h1>
                {#if !hasCalculated}
                    <div in:fade={{ delay: 400, duration: 800 }} class="max-w-xs sm:max-w-md space-y-4 sm:space-y-6">
                        <p class="text-slate-500 text-base sm:text-lg leading-relaxed font-medium">
                            En brutal, men ærlig visualisering af den tid du har haft, og den tid der er tilbage.
                        </p>
                        <p class="text-slate-300 text-[10px] sm:text-sm font-bold tracking-[0.2em] uppercase">
                            Baseret på Danmarks Statistik
                        </p>
                    </div>
                {/if}
            </div>

            <div class="flex flex-col items-center gap-2">
                <div class="flex items-center gap-2 sm:gap-3 bg-slate-50 p-1 border border-slate-200 shadow-sm transition-all duration-1000 {!hasCalculated ? 'scale-100 sm:scale-125 mt-4 sm:mt-8' : 'scale-90 sm:scale-100'}">
                    <div class="flex items-center px-2 sm:px-4 border-r border-slate-200">
                        <span class="text-[9px] sm:text-[10px] uppercase font-black text-slate-400 mr-2 sm:mr-3">Alder</span>
                        <input 
                            type="number" 
                            bind:value={age} 
                            min={MIN_AGE} 
                            max={MAX_AGE}
                            class="w-10 sm:w-12 bg-transparent font-black focus:outline-none text-sm sm:text-base"
                            oninput={(e) => {
                                const val = parseInt(e.currentTarget.value);
                                if (val > MAX_AGE) age = MAX_AGE;
                            }}
                            onblur={() => {
                                if (age < MIN_AGE) age = MIN_AGE;
                                if (age > MAX_AGE) age = MAX_AGE;
                            }}
                        />
                    </div>
                    <div class="flex items-center px-2 sm:px-4">
                        <span class="text-[9px] sm:text-[10px] uppercase font-black text-slate-400 mr-2 sm:mr-3">Køn</span>
                        <select 
                            bind:value={gender}
                            class="bg-transparent font-black focus:outline-none text-sm sm:text-base cursor-pointer appearance-none uppercase"
                        >
                            <option value="male">M</option>
                            <option value="female">K</option>
                        </select>
                    </div>
                    <button 
                        onclick={hasCalculated ? reset : calculate}
                        class="bg-slate-900 text-white text-[9px] sm:text-[11px] uppercase font-black px-4 sm:px-6 py-2 sm:py-3 hover:bg-indigo-600 transition-all active:scale-95 whitespace-nowrap"
                    >
                        {hasCalculated ? 'Ret' : 'Se din fremtid'}
                    </button>
                </div>
                {#if !hasCalculated}
                    <p class="text-[8px] sm:text-[9px] text-slate-300 font-bold uppercase tracking-wider mt-6 sm:mt-10" in:fade={{ delay: 600 }}>
                        Data tilgængelig for aldre mellem {MIN_AGE} og {MAX_AGE} år
                    </p>
                {/if}
            </div>

            {#if !hasCalculated}
                <div class="absolute bottom-8 sm:bottom-12 w-full flex justify-center opacity-20" in:fade={{ delay: 800 }}>
                    <div class="grid grid-cols-10 gap-1">
                        {#each Array(50) as _}
                            <div class="w-1 h-1 sm:w-1.5 sm:h-1.5 bg-slate-400"></div>
                        {/each}
                    </div>
                </div>
            {/if}
        </div>
    </header>

    {#if hasCalculated}
        <div class="pt-24 sm:pt-32 pb-12 px-4 sm:px-6 max-w-[2400px] mx-auto" in:fade={{ duration: 1200 }}>
            <!-- Stats Overlay (Floating) -->
            <div class="flex flex-wrap gap-6 sm:gap-12 mb-12 sm:mb-20 border-l-4 border-slate-900 pl-4 sm:pl-8 py-2" in:fly={{ y: 20, delay: 200 }}>
                <div>
                    <span class="block text-[9px] sm:text-[11px] uppercase font-black text-slate-400 tracking-[0.2em] mb-1">Levede uger</span>
                    <span class="text-3xl sm:text-5xl font-black tabular-nums">{animatedLivedWeeks}</span>
                </div>
                <div>
                    <span class="block text-[9px] sm:text-[11px] uppercase font-black text-slate-400 tracking-[0.2em] mb-1">Resterende</span>
                    <span class="text-3xl sm:text-5xl font-black tabular-nums text-emerald-500">{data.remainingWeeks}</span>
                </div>
                <div>
                    <span class="block text-[9px] sm:text-[11px] uppercase font-black text-slate-400 tracking-[0.2em] mb-1">Forventet</span>
                    <span class="text-3xl sm:text-5xl font-black tabular-nums text-slate-300">{data.totalExpectedYears.toFixed(1)} <span class="text-xs sm:text-sm">år</span></span>
                </div>
            </div>

            <!-- Ultra Wide Grid -->
            <div class="space-y-0.5 sm:space-y-1" in:fade={{ delay: 400 }}>
                {#each Array(Math.ceil(data.totalExpectedWeeks / 52)) as _, yearIndex}
                    <div class="flex items-center group">
                        <span class="w-6 sm:w-8 text-[7px] sm:text-[9px] text-slate-300 font-black font-mono group-hover:text-slate-900 transition-colors pr-1 sm:pr-2 text-right">
                            {yearIndex.toString().padStart(2, '0')}
                        </span>
                        <div class="flex gap-[1px] sm:gap-0.5 flex-1 overflow-hidden">
                            {#each Array(52) as _, weekIndex}
                                {@const absoluteWeek = yearIndex * 52 + weekIndex}
                                {#if absoluteWeek < data.totalExpectedWeeks}
                                    <div 
                                        class="aspect-square flex-1 min-w-[1px] transition-all duration-1000 ease-out"
                                        class:bg-slate-900={absoluteWeek < animatedLivedWeeks}
                                        class:bg-emerald-400={absoluteWeek >= data.livedWeeks && absoluteWeek < data.totalExpectedWeeks}
                                        class:bg-slate-100={absoluteWeek >= animatedLivedWeeks && absoluteWeek < data.livedWeeks}
                                        style="transition-delay: {(weekIndex * 15) + (yearIndex * 5)}ms"
                                    ></div>
                                {/if}
                            {/each}
                        </div>
                    </div>
                {/each}
            </div>
            
            <footer class="mt-20 sm:mt-32 pb-12 sm:pb-16 border-t border-slate-100 pt-8 sm:pt-12 flex flex-col md:flex-row justify-between items-start md:items-end gap-6 sm:gap-8 px-2 sm:px-4">
                <div class="space-y-2 sm:space-y-4">
                    <div class="text-[9px] sm:text-[11px] text-slate-400 font-bold uppercase tracking-widest leading-relaxed">
                        Hver boks er én uge af dit liv.<br class="sm:hidden"> Beregnet inklusiv indeværende år.
                    </div>
                    <div class="text-[8px] sm:text-[10px] text-slate-300">
                        Datakilde: <a href="https://www.dst.dk/da/Statistik/emner/borgere/befolkning/middellevetid" target="_blank" rel="noopener noreferrer" class="underline hover:text-slate-600 transition-colors">Danmarks Statistik (Middellevetid)</a>
                    </div>
                </div>
                <div class="flex gap-6 sm:gap-8">
                    <div class="flex items-center gap-2 sm:gap-3">
                        <div class="w-2 h-2 sm:w-3 sm:h-3 bg-slate-900"></div>
                        <span class="text-[9px] sm:text-[11px] font-bold uppercase tracking-wider">Levede</span>
                    </div>
                    <div class="flex items-center gap-2 sm:gap-3">
                        <div class="w-2 h-2 sm:w-3 sm:h-3 bg-emerald-400"></div>
                        <span class="text-[9px] sm:text-[11px] font-bold uppercase tracking-wider">Fremtid</span>
                    </div>
                </div>
            </footer>
        </div>
    {/if}
</main>

<style>
    :global(body) {
        background-color: white;
        cursor: default;
    }
    
    /* Chrome, Safari, Edge, Opera */
    input::-webkit-outer-spin-button,
    input::-webkit-inner-spin-button {
        -webkit-appearance: none;
        margin: 0;
    }

    /* Firefox */
    input[type=number] {
        -moz-appearance: textfield;
    }
</style>
