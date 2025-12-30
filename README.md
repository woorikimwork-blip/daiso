# daiso
<!DOCTYPE html>

<html lang="ko">
<head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Cover Slide</title>
<link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700;900&amp;display=swap" rel="stylesheet"/>
<link href="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.4.0/css/all.min.css" rel="stylesheet"/>
<style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
            background-color: #f3f4f6;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }
        .slide-container {
            width: 1280px;
            height: 720px;
            background-color: #ffffff;
            position: relative;
            overflow: hidden;
            display: flex;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        .font-noto {
            font-family: 'Noto Sans KR', sans-serif;
        }
        .decorative-circle {
            position: absolute;
            border-radius: 50%;
            background-color: rgba(255,255,255,0.05);
        }
    </style>
</head>
<body>
<div class="slide-container">
<!-- Left Content Section -->
<div class="flex-1 flex flex-col justify-center pl-24 pr-12 z-10 bg-white">
<!-- Top Branding/Tag -->
<div class="mb-8">
<div class="inline-flex items-center space-x-2 border-b-2 border-blue-900 pb-1">
<span class="text-blue-900 font-bold tracking-widest uppercase text-sm">Healthcare Market Research</span>
</div>
</div>
<!-- Main Title -->
<h1 class="text-6xl font-black text-gray-900 leading-tight mb-4 tracking-tight">
                철 결핍성<br/>
<span class="text-blue-800">빈혈 치료제</span><br/>
                시장 분석
            </h1>
<!-- Subtitle -->
<h2 class="text-3xl text-gray-600 font-light mb-8">
                2022–2030 글로벌 전망
            </h2>
<!-- Divider -->
<div class="w-20 h-1.5 bg-blue-600 mb-10"></div>
<!-- Description -->
<div class="max-w-xl">
<p class="text-gray-500 text-lg leading-relaxed">
                    시장 규모 및 성장 동인, 주요 세그먼트 분석,<br/>
                    지역별 현황 및 글로벌 경쟁 환경에 대한 종합 보고서
                </p>
</div>
<!-- Footer Date -->
<div class="mt-16 flex items-center text-gray-400 text-sm font-medium">
<i class="far fa-calendar-check mr-2"></i>
<p>2025년 12월 29일 발행</p>
</div>
</div>
<!-- Right Visual Section -->
<div class="w-[480px] bg-[#002b49] relative flex flex-col justify-center items-center overflow-hidden">
<!-- Decorative Elements -->
<div class="decorative-circle w-96 h-96 -top-20 -right-20"></div>
<div class="decorative-circle w-64 h-64 bottom-20 -left-10"></div>
<!-- Icon/Graphic -->
<div class="relative z-10 text-white text-opacity-90 flex flex-col items-center">
<div class="w-32 h-32 border-4 border-blue-400 rounded-full flex items-center justify-center mb-6 shadow-lg bg-[#00365a]">
<i class="fas fa-capsules text-5xl text-white"></i>
</div>
<div class="w-24 h-24 border-2 border-blue-300 rounded-full flex items-center justify-center absolute top-0 -right-8 opacity-60 bg-[#002b49]">
<i class="fas fa-heartbeat text-3xl text-blue-200"></i>
</div>
<div class="text-center px-10 mt-4">
<p class="text-blue-100 text-lg font-light tracking-wide border-t border-blue-800 pt-4">
                        Comprehensive<br/>Market Insights
                    </p>
</div>
</div>
<!-- Bottom Pattern -->
<div class="absolute bottom-0 w-full h-2 bg-blue-500"></div>
<div class="absolute bottom-0 w-2/3 h-2 bg-blue-300 right-0"></div>
</div>
</div>
</body>
</html>
<!DOCTYPE html>

<html lang="ko">
<head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Market Snapshot</title>
<link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700;900&amp;display=swap" rel="stylesheet"/>
<link href="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.4.0/css/all.min.css" rel="stylesheet"/>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
            background-color: #e5e7eb;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }
        .slide-container {
            width: 1280px;
            height: 720px;
            background-color: #ffffff;
            position: relative;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        .header-stripe {
            background-color: #002b49;
            height: 12px;
            width: 100%;
        }
        .kpi-card {
            transition: all 0.3s ease;
            border-left: 6px solid #1e3a8a;
        }
        .chart-container {
            position: relative;
            height: 350px;
            width: 100%;
        }
    </style>
</head>
<body>
<div class="slide-container">
<!-- Top Branding Stripe -->
<div class="header-stripe"></div>
<!-- Header Section -->
<div class="px-16 pt-10 pb-4 flex justify-between items-end border-b border-gray-200 mx-16">
<div>
<h1 class="text-4xl font-bold text-gray-900 mb-1">시장 개요 및 규모</h1>
<p class="text-lg text-gray-500 font-medium tracking-wide">Market Snapshot: 2022–2030 Growth Trajectory</p>
</div>
<div class="text-right">
<span class="bg-blue-100 text-blue-800 text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider">Market Data</span>
</div>
</div>
<!-- Main Content -->
<div class="flex-1 px-16 py-10 flex space-x-12">
<!-- Left Column: KPI Cards -->
<div class="w-1/3 flex flex-col justify-between space-y-6">
<!-- KPI 1: 2022 Market Size -->
<div class="kpi-card bg-gray-50 p-6 rounded-r-lg shadow-sm flex-1 flex flex-col justify-center">
<div class="flex items-center text-gray-500 mb-2 font-medium">
<i class="fas fa-history mr-2"></i>
<p>2022년 시장 규모</p>
</div>
<p class="text-5xl font-black text-gray-800 tracking-tight">$44.9<span class="text-2xl font-bold text-gray-500 ml-1">억</span></p>
<p class="text-sm text-gray-400 mt-2 font-light">약 6조 원 규모로 평가됨</p>
</div>
<!-- KPI 2: 2030 Forecast -->
<div class="kpi-card bg-blue-50 p-6 rounded-r-lg shadow-sm flex-1 flex flex-col justify-center border-blue-600" style="border-left-color: #2563eb;">
<div class="flex items-center text-blue-700 mb-2 font-medium">
<i class="fas fa-chart-line mr-2"></i>
<p>2030년 전망</p>
</div>
<p class="text-5xl font-black text-blue-900 tracking-tight">$80.6<span class="text-2xl font-bold text-blue-700 ml-1">억</span></p>
<p class="text-sm text-blue-400 mt-2 font-light">시장 규모 약 2배 성장 예상</p>
</div>
<!-- KPI 3: CAGR -->
<div class="kpi-card bg-gray-900 p-6 rounded-r-lg shadow-md flex-1 flex flex-col justify-center text-white border-black">
<div class="flex items-center text-gray-300 mb-2 font-medium">
<i class="fas fa-percentage mr-2"></i>
<p>연평균 성장률 (2023-2030)</p>
</div>
<div class="flex items-baseline">
<p class="text-5xl font-black text-white tracking-tight">7.6%</p>
<i class="fas fa-arrow-up ml-3 text-green-400 text-2xl"></i>
</div>
<p class="text-sm text-gray-400 mt-2 font-light">안정적인 고성장세 유지</p>
</div>
</div>
<!-- Right Column: Chart & Analysis -->
<div class="w-2/3 flex flex-col">
<!-- Chart Area -->
<div class="bg-white rounded-xl mb-6 flex-1 flex flex-col">
<div class="flex items-center justify-between mb-2">
<h3 class="text-xl font-bold text-gray-800">시장 규모 예측 (단위: 억 달러)</h3>
<div class="flex space-x-4 text-sm text-gray-500">
<div class="flex items-center"><span class="w-3 h-3 rounded-full bg-gray-300 mr-2"></span>2022 Actual</div>
<div class="flex items-center"><span class="w-3 h-3 rounded-full bg-blue-600 mr-2"></span>2030 Forecast</div>
</div>
</div>
<div class="chart-container">
<canvas id="marketChart"></canvas>
</div>
</div>
<!-- Drivers Box -->
<div class="bg-blue-50 border border-blue-100 rounded-xl p-6 relative">
<div class="absolute -top-3 left-6 bg-blue-600 text-white text-xs font-bold px-3 py-1 rounded shadow-sm">
                        KEY GROWTH DRIVERS
                    </div>
<div class="grid grid-cols-3 gap-6 mt-2">
<div class="flex flex-col items-center text-center">
<div class="w-12 h-12 bg-white rounded-full flex items-center justify-center text-blue-600 shadow-sm mb-3">
<i class="fas fa-utensils text-xl"></i>
</div>
<p class="font-bold text-gray-800 mb-1">철분 섭취 부족</p>
<p class="text-xs text-gray-500 leading-snug">현대인의 불규칙한 식습관 및 영양 불균형</p>
</div>
<div class="flex flex-col items-center text-center border-l border-blue-100">
<div class="w-12 h-12 bg-white rounded-full flex items-center justify-center text-blue-600 shadow-sm mb-3">
<i class="fas fa-user-injured text-xl"></i>
</div>
<p class="font-bold text-gray-800 mb-1">흡수 능력 저하</p>
<p class="text-xs text-gray-500 leading-snug">만성 질환 및 소화기 계통 문제 증가</p>
</div>
<div class="flex flex-col items-center text-center border-l border-blue-100">
<div class="w-12 h-12 bg-white rounded-full flex items-center justify-center text-blue-600 shadow-sm mb-3">
<i class="fas fa-users text-xl"></i>
</div>
<p class="font-bold text-gray-800 mb-1">고령 인구 증가</p>
<p class="text-xs text-gray-500 leading-snug">노인성 빈혈 유병률 및 의료 수요 확대</p>
</div>
</div>
</div>
</div>
</div>
<!-- Footer -->
<div class="h-12 bg-white border-t border-gray-100 px-16 flex items-center justify-between text-xs text-gray-400">
<p>Source: Market Research &amp; Analysis 2023</p>
<p>철 결핍성 빈혈 치료제 시장 분석 | 02</p>
</div>
</div>
<script>
        const ctx = document.getElementById('marketChart').getContext('2d');
        
        // Custom plugin to draw connecting line
        const connectingLinePlugin = {
            id: 'connectingLine',
            beforeDraw: (chart) => {
                const { ctx, scales: { x, y } } = chart;
                const dataset = chart.data.datasets[0];
                const meta = chart.getDatasetMeta(0);
                
                const startX = meta.data[0].x;
                const startY = meta.data[0].y;
                const endX = meta.data[meta.data.length - 1].x;
                const endY = meta.data[meta.data.length - 1].y;

                ctx.save();
                ctx.beginPath();
                ctx.moveTo(startX, startY);
                ctx.lineTo(endX, endY);
                ctx.lineWidth = 2;
                ctx.strokeStyle = '#93c5fd'; // light blue
                ctx.setLineDash([5, 5]);
                ctx.stroke();
                ctx.restore();
            }
        };

        new Chart(ctx, {
            type: 'bar',
            data: {
                labels: ['2022', '2023', '2024', '2025', '2026', '2027', '2028', '2029', '2030'],
                datasets: [{
                    label: '시장 규모 (억 달러)',
                    data: [44.9, 48.3, 52.0, 56.0, 60.2, 64.8, 69.7, 75.0, 80.6], // Interpolated data for smoother visual
                    backgroundColor: (context) => {
                        const index = context.dataIndex;
                        const value = context.dataset.data[index];
                        return (index === 0) ? '#cbd5e1' : (index === 8) ? '#1e40af' : '#e2e8f0';
                    },
                    borderRadius: 4,
                    barThickness: 40
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        display: false
                    },
                    tooltip: {
                        backgroundColor: 'rgba(0, 43, 73, 0.9)',
                        padding: 10,
                        titleFont: { size: 14, family: "'Noto Sans KR', sans-serif" },
                        bodyFont: { size: 14, family: "'Noto Sans KR', sans-serif" },
                        callbacks: {
                            label: function(context) {
                                return '$' + context.raw + ' 억';
                            }
                        }
                    }
                },
                scales: {
                    y: {
                        beginAtZero: true,
                        grid: {
                            borderDash: [2, 2],
                            color: '#f1f5f9'
                        },
                        ticks: {
                            font: { family: "'Noto Sans KR', sans-serif" },
                            callback: function(value) {
                                return '$' + value;
                            }
                        },
                        max: 90
                    },
                    x: {
                        grid: {
                            display: false
                        },
                        ticks: {
                            font: { family: "'Noto Sans KR', sans-serif", weight: 'bold' }
                        }
                    }
                }
            },
            plugins: [connectingLinePlugin]
        });
    </script>
</body>
</html>
