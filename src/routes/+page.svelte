<script lang="ts">
    import { onMount, tick } from "svelte";
    import { fade, fly } from "svelte/transition";
    import { cubicOut } from "svelte/easing";
    import { tweened, spring } from "svelte/motion";
    import {
        Chart,
        Title,
        Tooltip,
        Legend,
        BarElement,
        BarController,
        DoughnutController,
        CategoryScale,
        LinearScale,
        ArcElement,
    } from "chart.js";

    // Register ChartJS components
    Chart.register(
        Title,
        Tooltip,
        Legend,
        BarElement,
        BarController,
        DoughnutController,
        CategoryScale,
        LinearScale,
        ArcElement,
    );

    let employmentCanvas: HTMLCanvasElement;
    let educationCanvas: HTMLCanvasElement;
    let employmentChart: Chart | null = null;
    let educationChart: Chart | null = null;

    // Animated counters
    const employmentCount = tweened(0, { duration: 2000, easing: cubicOut });
    const educationCount = tweened(0, { duration: 2000, easing: cubicOut });
    const volunteerCount = tweened(0, { duration: 2000, easing: cubicOut });
    const pressureCount = tweened(0, { duration: 2000, easing: cubicOut });

    // Parallax
    const mouseX = spring(0, { stiffness: 0.05, damping: 0.25 });
    const mouseY = spring(0, { stiffness: 0.05, damping: 0.25 });

    let mounted = false;
    let innerWidth = 0;
    let innerHeight = 0;

    function handleMouseMove(event: MouseEvent) {
        const { clientX, clientY } = event;
        const centerCompositionX = innerWidth / 2;
        const centerCompositionY = innerHeight / 2;

        // Calculate distance from center, normalized -1 to 1
        const x = (clientX - centerCompositionX) / centerCompositionX;
        const y = (clientY - centerCompositionY) / centerCompositionY;

        mouseX.set(x);
        mouseY.set(y);
    }

    onMount(() => {
        mounted = true;

        // Wait for DOM to update so canvas elements exist
        tick().then(() => {
            // Trigger counters
            employmentCount.set(77);
            educationCount.set(74);
            volunteerCount.set(51);
            pressureCount.set(61);

            // 1. Employment Chart
            if (employmentCanvas) {
                employmentChart = new Chart(employmentCanvas, {
                    type: "bar",
                    data: {
                        labels: ["2014", "2024"],
                        datasets: [
                            {
                                label: "% Jongeren met Betaald Werk (15-25 jaar)",
                                data: [68, 77],
                                backgroundColor: [
                                    "rgba(255, 255, 255, 0.5)",
                                    "rgba(255, 255, 255, 0.9)",
                                ],
                                borderColor: [
                                    "rgba(255, 255, 255, 1)",
                                    "rgba(255, 255, 255, 1)",
                                ],
                                borderWidth: 1,
                            },
                        ],
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        animation: {
                            duration: 2000,
                            easing: "easeOutQuart",
                        },
                        plugins: {
                            legend: { display: false },
                            title: {
                                display: true,
                                text: "Arbeidsparticipatie Stijgt",
                                color: "white",
                                font: { size: 16 },
                            },
                        },
                        scales: {
                            y: {
                                beginAtZero: true,
                                ticks: { color: "white" },
                                grid: { color: "rgba(255,255,255,0.1)" },
                            },
                            x: {
                                ticks: { color: "white" },
                                grid: { display: false },
                            },
                        },
                    },
                });
            }

            // 2. Education Chart
            if (educationCanvas) {
                educationChart = new Chart(educationCanvas, {
                    type: "doughnut",
                    data: {
                        labels: ["School + Werk", "Alleen School/Anders"],
                        datasets: [
                            {
                                data: [74, 26],
                                backgroundColor: [
                                    "rgba(255, 200, 150, 0.9)",
                                    "rgba(255, 255, 255, 0.2)",
                                ],
                                borderColor: [
                                    "rgba(255, 255, 255, 1)",
                                    "rgba(255, 255, 255, 0.5)",
                                ],
                                borderWidth: 1,
                            },
                        ],
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        animation: {
                            duration: 2000,
                            easing: "easeOutQuart",
                            delay: 500, // Start slightly after the first one
                        },
                        plugins: {
                            legend: {
                                position: "bottom",
                                labels: { color: "white" },
                            },
                            title: {
                                display: true,
                                text: "Combinatie School & Werk",
                                color: "white",
                                font: { size: 16 },
                            },
                        },
                    },
                });
            }
        });

        return () => {
            if (employmentChart) employmentChart.destroy();
            if (educationChart) educationChart.destroy();
        };
    });
</script>

<svelte:window
    bind:innerWidth
    bind:innerHeight
    on:mousemove={handleMouseMove}
/>

<div
    class="min-h-screen w-full bg-cover bg-center flex items-center justify-center p-4 sm:p-8 font-sans overflow-hidden perspective-1000"
    style="background-image: url('/poster_bg.png'); "
>
    <!-- Background overlay with parallax -->
    <div
        class="absolute inset-0 bg-black/30 backdrop-blur-[2px]"
        style="transform: translate({$mouseX * -10}px, {$mouseY * -10}px)"
    ></div>

    {#if mounted}
        <div
            in:fade={{ duration: 1000 }}
            class="relative z-10 w-full max-w-4xl bg-white/10 backdrop-blur-xl rounded-3xl border border-white/20 shadow-2xl overflow-hidden text-white p-8 md:p-12 transition-transform duration-100 ease-out"
            style="transform: rotateX({$mouseY * -2}deg) rotateY({$mouseX *
                2}deg)"
        >
            <!-- Header -->
            <header class="text-center mb-12">
                <div in:fly={{ y: -50, duration: 1000, delay: 200 }}>
                    <h1
                        class="text-5xl md:text-7xl font-extrabold mb-4 tracking-tight drop-shadow-md"
                    >
                        <span
                            class="opacity-60 line-through decoration-red-500 decoration-4"
                            >Luie</span
                        > Jongeren?
                    </h1>
                    <p class="text-xl md:text-3xl font-light opacity-90">
                        De feiten spreken anders.
                    </p>
                </div>
            </header>

            <!-- Grid Layout -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 md:gap-12">
                <!-- Card 1: Employment -->
                <div
                    in:fly={{ y: 50, duration: 800, delay: 400 }}
                    class="bg-black/20 p-6 rounded-2xl border border-white/10 hover:bg-black/40 hover:scale-105 hover:shadow-2xl transition-all duration-300 transform"
                >
                    <div class="h-64 relative">
                        <canvas bind:this={employmentCanvas}></canvas>
                    </div>
                    <p class="mt-4 text-center text-sm opacity-80">
                        Meer jongeren werken dan ooit. Van 68% in 2014 naar <span
                            class="font-bold text-white text-lg"
                            >{Math.round($employmentCount)}%</span
                        >
                        nu.
                        <br /><span class="text-xs italic"
                            >(Bron: CBS 2024)</span
                        >
                    </p>
                </div>

                <!-- Card 2: Prestatiedruk / School -->
                <div
                    in:fly={{ y: 50, duration: 800, delay: 600 }}
                    class="bg-black/20 p-6 rounded-2xl border border-white/10 hover:bg-black/40 hover:scale-105 hover:shadow-2xl transition-all duration-300 flex flex-col justify-between transform"
                >
                    <div class="h-64 relative flex items-center justify-center">
                        <canvas bind:this={educationCanvas}></canvas>
                    </div>
                    <p class="mt-4 text-center text-sm opacity-80">
                        <span class="font-bold text-white text-lg"
                            >{Math.round($educationCount)}%</span
                        >
                        van de jongeren combineert hun opleiding met een bijbaan.
                        <br /><span class="text-xs italic">(Bron: CBS/TNO)</span
                        >
                    </p>
                </div>

                <!-- Card 3: Volunteering (Full Width) -->
                <div
                    in:fly={{ y: 50, duration: 800, delay: 800 }}
                    class="md:col-span-2 bg-gradient-to-r from-orange-500/20 to-pink-500/20 p-8 rounded-2xl border border-white/10 flex flex-col md:flex-row items-center justify-around gap-6 hover:scale-105 hover:shadow-2xl transition-all duration-300 transform"
                >
                    <div class="text-center md:text-left">
                        <h2 class="text-4xl font-bold mb-2 tabular-nums">
                            {Math.round($volunteerCount)}%
                        </h2>
                        <p class="text-lg opacity-90">Doet vrijwilligerswerk</p>
                    </div>
                    <div class="h-12 w-[1px] bg-white/30 hidden md:block"></div>
                    <div class="text-center md:text-left max-w-lg">
                        <p class="text-base leading-relaxed">
                            Jongeren zijn maatschappelijk betrokken. Meer dan de
                            helft zet zich onbetaald in voor sportclubs, scholen
                            of de zorg. Daarnaast ervaart <span
                                class="font-bold"
                                >{Math.round($pressureCount)}%</span
                            > prestatiedruk door hun hoge ambities.
                        </p>
                        <p class="text-xs italic mt-2 opacity-70">
                            Bron: NJi 2024
                        </p>
                    </div>
                </div>
            </div>

            <!-- Footer -->
            <footer
                in:fade={{ duration: 1000, delay: 1200 }}
                class="mt-12 text-center opacity-60 text-sm"
            >
                <p>Gegenereerd door Quotial AI • Samen tegen vooroordelen</p>
            </footer>
        </div>
    {/if}
</div>

<style>
    :global(body) {
        margin: 0;
        background-color: #1a1a1a;
    }
    .perspective-1000 {
        perspective: 1000px;
    }
</style>
