<script>
    import { onMount } from "svelte";
    import { gsap } from "gsap";
    import sunDog from "./lib/sunDog.png";

    let city = "";
    let weather = null;
    let sunRef;

    onMount(() => {
        gsap.to(sunRef, {
            y: -15,
            duration: 2,
            repeat: -1,
            yoyo: true,
            ease: "power1.inOut"
        });

        gsap.to(".float", {
            y: -10,
            duration: 3,
            repeat: -1,
            yoyo: true,
            ease: "sine.inOut"
        });
    });

    async function getWeather() {
        if (!city) return alert("Please enter a city");

        try {
            const geoRes = await fetch(
                `https://geocoding-api.open-meteo.com/v1/search?name=${city}&count=1`
            );
            const geoData = await geoRes.json();

            if (!geoData.results || geoData.results.length === 0) {
                alert("City not found!");
                return;
            }

            const { latitude, longitude } = geoData.results[0];

            const weatherRes = await fetch(
                `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true`
            );
            const weatherData = await weatherRes.json();

            weather = weatherData.current_weather;
        } catch (err) {
            console.error(err);
            alert("Error fetching weather data");
        }
    }
</script>

<main class="screen">

    <!-- عناصر ديكور لملء اليمين -->
    <div class="decor rainbow float">🌈</div>
    <div class="decor star1 float">⭐</div>
    <div class="decor star2 float">✨</div>

    <!-- السحب -->
    <div class="cloud cloud1"></div>
    <div class="cloud cloud2"></div>

    <!-- الشمس الكلب الشفافة -->
    <img bind:this={sunRef} src={sunDog} alt="sun" class="sun" />

    <h1 class="title">Cute Weather App 🌸</h1>

    <div class="inputBox">
        <input type="text" placeholder="Enter city..." bind:value={city} />
        <button on:click={getWeather}>Search 🌟</button>
    </div>

    {#if weather}
        <div class="card float">
            <h2>{city}</h2>
            <p>🌡️ Temperature: {weather.temperature}°C</p>
            <p>💨 Wind: {weather.windspeed} km/h</p>
        </div>
    {/if}
</main>

<style>
    * {
        font-family: "Poppins", sans-serif;
        user-select: none;
    }

    .screen {
        width: 100vw;
        height: 100vh;
        background: linear-gradient(to bottom right, #ffc8e8, #cfe1ff);
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: flex-start;
        padding-top: 30px;
        overflow: hidden;
        position: relative;
    }

    /* شمس كلب أكبر وبدون خلفية */
    .sun {
        width: 230px;
        margin-bottom: 10px;
        animation: glow 3s infinite ease-in-out;
    }

    @keyframes glow {
        0% { filter: drop-shadow(0 0 10px #ff89c6); }
        50% { filter: drop-shadow(0 0 22px #ff60b5); }
        100% { filter: drop-shadow(0 0 10px #ff89c6); }
    }

    /* عنوان */
    .title {
        font-size: 45px;
        font-weight: 900;
        color: #ff3ba5;
        margin-bottom: 20px;
        text-shadow: 0 0 10px white;
    }

    /* صندوق الإدخال */
    .inputBox {
        display: flex;
        gap: 12px;
        margin-bottom: 15px;
    }

    input {
        padding: 12px 18px;
        font-size: 18px;
        width: 260px;
        border-radius: 14px;
        border: none;
        outline: none;
        background: white;
        box-shadow: 0 0 12px rgba(255, 255, 255, 0.6);
    }

    button {
        padding: 12px 18px;
        font-size: 18px;
        background: #ff66c4;
        border: none;
        border-radius: 14px;
        color: white;
        cursor: pointer;
        transition: 0.2s;
        box-shadow: 0 0 10px #ff99dd;
    }

    button:hover {
        background: #ff3ba5;
        transform: scale(1.05);
    }

    /* الكارد */
    .card {
        background: rgba(255, 255, 255, 0.35);
        padding: 25px;
        border-radius: 18px;
        backdrop-filter: blur(14px);
        box-shadow: 0 0 15px rgba(255, 255, 255, 0.6);
        text-align: center;
        margin-top: 20px;
    }

    /* السحب */
    .cloud {
        position: absolute;
        background: white;
        width: 120px;
        height: 50px;
        border-radius: 40px;
        opacity: 0.8;
        filter: blur(1px);
        animation: moveCloud 18s linear infinite;
    }

    .cloud1 { top: 150px; left: -200px; animation-delay: 0s; }
    .cloud2 { top: 230px; left: -300px; animation-delay: 5s; }

    @keyframes moveCloud {
        0% { transform: translateX(0); }
        100% { transform: translateX(140vw); }
    }

    /* عناصر الزينة يمين الشاشة */
    .decor {
        position: absolute;
        font-size: 40px;
        right: 40px;
        opacity: 0.9;
    }

    .rainbow { top: 220px; }
    .star1 { top: 300px; font-size: 30px; }
    .star2 { top: 360px; font-size: 26px; }
</style>
