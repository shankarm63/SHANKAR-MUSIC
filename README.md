[Uploading saved_resource.html…]()
<!DOCTYPE html>
<!-- saved from url=(0048)https://app.onecompiler.com/448mhpmwc_448te2b4v/ -->
<html lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    
    <title>Music Player UI</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #090b0d;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            color: white;
            margin: 0;
        }

        .player {
            background: #707782;
            padding: 20px;
            width: 250px;
            text-align: center;
            border-radius: 10px;
        }

        .album {
            width: 200px;
            height: 200px;
            border-radius: 10px;
        }

        .progress {
            width: 100%;
            height: 6px;
            background: #ccc;
            margin: 15px 0;
            border-radius: 5px;
        }

        .bar {
            width: 40%;
            height: 100%;
            background: #18b2ef;
            border-radius: 5px;
        }

        .controls button {
            background: none;
            border: 2px solid white;
            color: white;
            padding: 8px 12px;
            margin: 5px;
            border-radius: 50%;
            cursor: pointer;
        }

        .controls button:hover {
            background: #18b2ef;
            border-color: #18b2ef;
        }

        .play {
            font-size: 18px;
        }
    </style>
</head>

<body>

<div class="player">
    <img src="./artworks-000101522719-pii6j5-t500x500.jpg" alt="Album Art" class="album">
    <p>I Wanna Be Yours</p>
    <p>Arctic Monkeys</p>

    <div class="progress">
        <div class="bar"></div>
    </div>

    <div class="controls">
        <button>⏮</button>
        <button class="play">▶</button>
        <button>⏭</button>
    </div>

    <p id="currentTime">Sat, 27 Dec 2025 10:15:09 GMT</p>
</div>

<script>
    function showTime() {
        document.getElementById('currentTime').innerHTML =
            new Date().toUTCString();
    }
    showTime();
    setInterval(showTime, 1000);
</script>

<script defer="" src="./vcd15cbe7772f49c399c6a5babf22c1241717689176015" integrity="sha512-ZpsOmlRQV6y907TI0dKBHq9Md29nnaEIPlkf84rnaERnq6zvWvPUqr2ft8M1aS28oN72PdrCzSjY4U6VaAw1EQ==" data-cf-beacon="{&quot;version&quot;:&quot;2024.11.0&quot;,&quot;token&quot;:&quot;b6c6421bde3c48e5ac7f9b8dbecc7bd7&quot;,&quot;r&quot;:1,&quot;server_timing&quot;:{&quot;name&quot;:{&quot;cfCacheStatus&quot;:true,&quot;cfEdge&quot;:true,&quot;cfExtPri&quot;:true,&quot;cfL4&quot;:true,&quot;cfOrigin&quot;:true,&quot;cfSpeedBrain&quot;:true},&quot;location_startswith&quot;:null}}" crossorigin="anonymous"></script>


</body></html>
