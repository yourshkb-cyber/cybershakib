# cybershakib
A typing website
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>cybertyping.com - Professional Typing Practice</title>
    <style>
        body {
            background-color: #D7CCC8; /* হালকা ব্রাউন */
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 0;
        }
        header {
            width: 100%;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: #5D4037;
            color: #FFD700;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }
        .container {
            margin-top: 50px;
            width: 80%;
            max-width: 900px;
        }
        #typing-area {
            background-color: #5D4037; /* ডার্ক ব্রাউন */
            color: #fff;
            padding: 30px;
            border: 5px solid #FFD700; /* হালকা গোল্ডেন */
            border-radius: 15px;
            min-height: 200px;
            font-size: 22px;
            line-height: 1.6;
            margin-bottom: 20px;
            position: relative;
            white-space: pre-wrap;
            word-wrap: break-word;
        }
        .input-field {
            width: 100%;
            padding: 15px;
            font-size: 18px;
            border-radius: 8px;
            border: 2px solid #5D4037;
        }
        .correct { color: #4CAF50; } /* সবুজ */
        .incorrect { color: #FF5252; background-color: rgba(255, 0, 0, 0.2); } /* লাল */
        .stats {
            display: flex;
            justify-content: space-between;
            margin-top: 10px;
            font-weight: bold;
            color: #5D4037;
        }
        .ads-box {
            margin-top: 30px;
            width: 100%;
            height: 100px;
            background: #bdbdbd;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px dashed #000;
        }
    </style>
</head>
<body>

<header>
    <div style="font-size: 24px; font-weight: bold;">cybertyping.com</div>
    <div>
        <button>Login</button>
        <select>
            <option>English</option>
            <option>Bengali</option>
        </select>
    </div>
</header>

<div class="container">
    <div class="stats">
        <span>Level: 7 (Master)</span>
        <span id="timer">Time: 30:00</span>
    </div>
    
    <div id="typing-area"></div>
    
    <input type="text" id="input-field" class="input-field" placeholder="টাইপিং শুরু করুন..." autofocus>

    <div class="ads-box">Advertisement Area</div>
</div>

<script>
    // লেভেল ৭ এর জন্য বিশাল প্যারাগ্রাফ (৩০ মিনিট প্র্যাকটিস এর জন্য এটি রিপিট হবে)
    const longText = `The digital era has transformed how we communicate and process information across the globe. Mastery of the keyboard is no longer just a skill but a necessity for the modern professional. In this Level 7 challenge, you will encounter complex symbols like #, $, %, and ^, along with numbers such as 987-654-3210 and various capitalizations. Precision is key. Accuracy will be marked in real-time: green for success and red for errors. Focus on the rhythm of your fingers. Engineering universities in Bangladesh like BUET or RUET often require high technical efficiency. Whether you are coding in Python or designing in Figma, speed matters. Let's practice with numbers: 1234567890. Now with symbols: @#!&*(). Keep going, do not stop. Your goal is to maintain a steady flow for the full duration. Consistency builds muscle memory. The quick brown fox jumps over the lazy dog repeatedly until the task is complete...`;
    
    // টেক্সট বড় করার জন্য কয়েকবার যোগ করা হলো
    const fullText = (longText + " ").repeat(20); 
    const typingArea = document.getElementById('typing-area');
    const inputField = document.getElementById('input-field');

    // প্রাথমিক ডিসপ্লে
    fullText.split('').forEach(char => {
        const span = document.createElement('span');
        span.innerText = char;
        typingArea.appendChild(span);
    });

    const characters = typingArea.querySelectorAll('span');

    inputField.addEventListener('input', () => {
        const inputVal = inputField.value.split('');
        
        characters.forEach((charSpan, index) => {
            const typedChar = inputVal[index];
            if (typedChar == null) {
                charSpan.classList.remove('correct', 'incorrect');
            } else if (typedChar === charSpan.innerText) {
                charSpan.classList.add('correct');
                charSpan.classList.remove('incorrect');
            } else {
                charSpan.classList.add('incorrect');
                charSpan.classList.remove('correct');
            }
        });
    });

    // ৩০ মিনিটের টাইমার লজিক
    let time = 1800;
    const timerDisplay = document.getElementById('timer');
    setInterval(() => {
        if(time > 0) {
            time--;
            let mins = Math.floor(time / 60);
            let secs = time % 60;
            timerDisplay.innerText = `Time: ${mins}:${secs < 10 ? '0' : ''}${secs}`;
        }
    }, 1000);
</script>

</body>
</html>
