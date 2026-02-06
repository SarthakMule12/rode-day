<!DOCTYPE html>
<html>
<head>
    <title>🌹 Happy Rose Day Bacchuu 🌹</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #ffe6ea;
            text-align: center;
            padding: 20px;
        }
        .box {
            background: white;
            padding: 20px;
            border-radius: 12px;
            max-width: 400px;
            margin: auto;
            box-shadow: 0 0 10px rgba(0,0,0,0.2);
        }
        button {
            padding: 10px 15px;
            margin: 8px;
            border: none;
            border-radius: 8px;
            background: #ff4d6d;
            color: white;
            cursor: pointer;
            font-size: 14px;
@@ -50,28 +50,28 @@

    <p id="question"></p>
    <button onclick="answer(true)">Yes 😊</button>
    <button onclick="answer(false)">Offcourse yes 😁</button>

    <p id="final"></p>
</div>

<script>
function rose(type) {
    let gf = document.getElementById("gf").value;
    let msg = "";

    if(type === 1) msg = "This red rose shows love ❤️";
    if(type === 2) msg = "This pink rose shows care 🌸";
    if(type === 3) msg = "This yellow rose brings happiness 🌼";
    if(type === 4) msg = "This white rose shows respect 🤍";

    document.getElementById("message").innerHTML =
        "Dear " + gf + ",<br>" + msg;

    document.getElementById("question").innerHTML =
        "Will you accept this rose?";
}

function answer(val) {
    let you = document.getElementById("you").value;

@@ -80,7 +80,7 @@
        "😊 Yay! Rose Day just became special.<br>— " + you;
    else
        document.getElementById("final").innerHTML =
        "🌹 😁😁😁😁.<br>— " + you;
}
</script>
</body>
