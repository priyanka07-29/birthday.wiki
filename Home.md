<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Maa!</title>
    <style>
        body {
            background-color:pink;
            font-family: 'Arial', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .container {
            text-align: center;
            padding: 20px;
            background-color: #fff;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
            border-radius: 10px;
            max-width: 400px;
        }
        h1 {
            font-size: 3rem;
            color: #ff6347;
            text-transform: uppercase;
            letter-spacing: 2px;
            animation: textAnimation 3s infinite alternate;
        }
        p {
            font-size: 1.5rem;
            color: #555;
            margin-top: 10px;
        }
        .heart {
            color: red;
            font-size: 2rem;
            animation: pulse 1.5s infinite;
        }
        @keyframes textAnimation {
            0% {
                color: #ff6347;
                transform: scale(1);
            }
            100% {
                color: #ff1493;
                transform: scale(1.1);
            }
        }
        @keyframes pulse {
            0% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.2);
            }
            100% {
                transform: scale(1);
            }
        }
        .button {
            display: inline-block;
            margin-top: 20px;
            padding: 12px 30px;
            background-color:red;
            color: white;s
            text-decoration: none;
            font-size: 1.2rem;
            border-radius: 30px;
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.2);
            transition: transform 0.2s ease;
        }
        .button:hover {
            transform: scale(1.1);
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Happy Birthday Maa!</h1>
        <p>Wishing you all the love and joy in the world. You mean everything to me.</p>
        <p class="heart">❤️</p>
        <a href="project2.html">mummy yha</a>
    </div>
</body>
</html>