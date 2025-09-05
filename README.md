// html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="index.css">
</head>
<body>
    <div class="containor">
        <div class="content">
            <div class="leftcontainor">
                <p class="pera1">Upskill your Frontend skills</p>
                <p class="pera2">Scan this QR code to improve your coding skills</p>
            </div>
            <div class="rightcontainor">
                    <img src="Screenshot 2025-09-05 115020.png" alt="" class="img">
                </div>
        </div>
    </div>
</body>
</html>



// css
*{
    height: 100%;
    width: 100%;
    margin: 0;
}
.containor{
    
    background-color: rgb(144, 165, 178);
    display: flex;
    justify-content: center;
    align-items: center;
}
.content{
    height: 60%;
    width: 60%;
    padding: 30px;
    background-color: white;
    gap: 20px;
    border-radius:15px; 
    display: flex;
    justify-content: center;
    align-items: center;
}
.leftcontainor{
    display: flex; 
    flex-direction: column;
    margin-top: 100px;
    gap: 10px;
}
.pera1 {
    font-weight: bold;
    font-size: 2rem;
}
.pera2{
    font-family: 'Roboto', sans-serif;
    font-weight: 50;
}
.rightcontainor {
    background-color: rgb(198, 126, 198);
    border-radius: 10px;
    display: flex;
    justify-content: center;
    align-items: center;
}
.img{
    height: 150px;
    width: 150px;
}


