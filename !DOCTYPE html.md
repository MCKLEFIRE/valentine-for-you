<!DOCTYPE html>

<html lang="en">

<head>

&nbsp;   <meta charset="UTF-8">

&nbsp;   <meta name="viewport" content="width=device-width, initial-scale=1.0">

&nbsp;   <title>Will You Be My Valentine?</title>

&nbsp;   <script src="https://cdn.tailwindcss.com"></script>

&nbsp;   <script src="https://unpkg.com/lucide@latest"></script>

&nbsp;   <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700\&family=Poppins:wght@300;400;600\&display=swap" rel="stylesheet">

&nbsp;   <style>

&nbsp;       body {

&nbsp;           font-family: 'Poppins', sans-serif;

&nbsp;           background: linear-gradient(135deg, #fdf2f8 0%, #fce7f3 50%, #fbcfe8 100%);

&nbsp;           overflow-x: hidden;

&nbsp;       }

&nbsp;       

&nbsp;       .romantic-font {

&nbsp;           font-family: 'Playfair Display', serif;

&nbsp;       }

&nbsp;       

&nbsp;       .heart-float {

&nbsp;           position: absolute;

&nbsp;           animation: float 6s ease-in-out infinite;

&nbsp;           opacity: 0.6;

&nbsp;       }

&nbsp;       

&nbsp;       @keyframes float {

&nbsp;           0%, 100% { transform: translateY(0px) rotate(0deg); }

&nbsp;           50% { transform: translateY(-20px) rotate(5deg); }

&nbsp;       }

&nbsp;       

&nbsp;       @keyframes heartbeat {

&nbsp;           0%, 100% { transform: scale(1); }

&nbsp;           50% { transform: scale(1.05); }

&nbsp;       }

&nbsp;       

&nbsp;       .heartbeat {

&nbsp;           animation: heartbeat 2s ease-in-out infinite;

&nbsp;       }

&nbsp;       

&nbsp;       .fade-in {

&nbsp;           animation: fadeIn 1s ease-out forwards;

&nbsp;       }

&nbsp;       

&nbsp;       @keyframes fadeIn {

&nbsp;           from { opacity: 0; transform: translateY(20px); }

&nbsp;           to { opacity: 1; transform: translateY(0); }

&nbsp;       }

&nbsp;       

&nbsp;       .scale-up {

&nbsp;           transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);

&nbsp;       }

&nbsp;       

&nbsp;       .shrink {

&nbsp;           transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);

&nbsp;       }

&nbsp;       

&nbsp;       .message-card {

&nbsp;           background: rgba(255, 255, 255, 0.9);

&nbsp;           backdrop-filter: blur(10px);

&nbsp;           border: 2px solid rgba(244, 114, 182, 0.3);

&nbsp;       }

&nbsp;       

&nbsp;       .flower-glow {

&nbsp;           box-shadow: 0 0 30px rgba(244, 114, 182, 0.4);

&nbsp;       }

&nbsp;   </style>

</head>

<body class="min-h-screen flex items-center justify-center relative">

&nbsp;   <!-- Floating Hearts Background -->

&nbsp;   <div class="absolute inset-0 overflow-hidden pointer-events-none">

&nbsp;       <i data-lucide="heart" class="heart-float text-pink-300 w-8 h-8 absolute top-20 left-10" style="animation-delay: 0s;"></i>

&nbsp;       <i data-lucide="heart" class="heart-float text-rose-300 w-6 h-6 absolute top-40 right-20" style="animation-delay: 1s;"></i>

&nbsp;       <i data-lucide="heart" class="heart-float text-pink-200 w-10 h-10 absolute bottom-32 left-20" style="animation-delay: 2s;"></i>

&nbsp;       <i data-lucide="heart" class="heart-float text-rose-200 w-5 h-5 absolute top-60 left-1/4" style="animation-delay: 3s;"></i>

&nbsp;       <i data-lucide="heart" class="heart-float text-pink-300 w-7 h-7 absolute bottom-20 right-10" style="animation-delay: 4s;"></i>

&nbsp;   </div>



&nbsp;   <!-- Initial Question Container -->

&nbsp;   <div id="question-container" class="text-center z-10 px-4 max-w-2xl mx-auto">

&nbsp;       <div class="mb-8">

&nbsp;           <i data-lucide="heart" class="w-16 h-16 text-rose-500 mx-auto heartbeat mb-4 fill-rose-100"></i>

&nbsp;           <h1 class="romantic-font text-4xl md:text-6xl font-bold text-rose-600 mb-2 drop-shadow-sm">

&nbsp;               Can you be my Valentine?

&nbsp;           </h1>

&nbsp;           <p class="text-rose-400 text-lg mt-2">I have something special to tell you... 💌</p>

&nbsp;       </div>

&nbsp;       

&nbsp;       <div class="flex flex-col sm:flex-row gap-4 justify-center items-center mt-8">

&nbsp;           <button id="yes-btn" onclick="handleYes()" 

&nbsp;               class="scale-up bg-gradient-to-r from-rose-500 to-pink-600 hover:from-rose-600 hover:to-pink-700 text-white font-bold py-4 px-8 rounded-full shadow-lg transform hover:scale-105 transition-all duration-300 flex items-center gap-2 text-lg min-w-\[120px] justify-center">

&nbsp;               <i data-lucide="heart" class="w-5 h-5 fill-white"></i>

&nbsp;               Yes

&nbsp;           </button>

&nbsp;           

&nbsp;           <button id="no-btn" onclick="handleNo()" 

&nbsp;               class="shrink bg-white hover:bg-gray-50 text-gray-600 font-semibold py-3 px-6 rounded-full shadow-md border-2 border-gray-200 transition-all duration-300 flex items-center gap-2 min-w-\[100px] justify-center">

&nbsp;               <i data-lucide="x" class="w-4 h-4"></i>

&nbsp;               No

&nbsp;           </button>

&nbsp;       </div>

&nbsp;       

&nbsp;       <p id="hint-text" class="mt-6 text-sm text-rose-400 opacity-0 transition-opacity duration-300">

&nbsp;           Are you sure? Try clicking "No" again... 😏

&nbsp;       </p>

&nbsp;   </div>



&nbsp;   <!-- Success Message Container (Hidden Initially) -->

&nbsp;   <div id="success-container" class="hidden z-10 px-4 max-w-3xl mx-auto w-full">

&nbsp;       <div class="message-card rounded-3xl p-8 md:p-12 shadow-2xl fade-in relative overflow-hidden">

&nbsp;           <!-- Decorative Background Elements -->

&nbsp;           <div class="absolute -top-10 -right-10 opacity-10">

&nbsp;               <i data-lucide="heart" class="w-40 h-40 text-rose-500 fill-rose-500"></i>

&nbsp;           </div>

&nbsp;           <div class="absolute -bottom-10 -left-10 opacity-10">

&nbsp;               <i data-lucide="heart" class="w-32 h-32 text-pink-500 fill-pink-500"></i>

&nbsp;           </div>

&nbsp;           

&nbsp;           <!-- Flower Image -->

&nbsp;           <div class="relative mb-6 rounded-2xl overflow-hidden flower-glow">

&nbsp;               <img src="http://static.photos/nature/1024x576/42" 

&nbsp;                    alt="Beautiful flowers" 

&nbsp;                    class="w-full h-64 md:h-80 object-cover rounded-2xl">

&nbsp;               <div class="absolute inset-0 bg-gradient-to-t from-rose-900/30 to-transparent"></div>

&nbsp;               <div class="absolute bottom-4 left-4 text-white">

&nbsp;                   <i data-lucide="sparkles" class="w-6 h-6 inline-block mr-2"></i>

&nbsp;                   <span class="font-semibold">For You</span>

&nbsp;               </div>

&nbsp;           </div>

&nbsp;           

&nbsp;           <!-- Message Content -->

&nbsp;           <div class="relative z-10">

&nbsp;               <h2 class="romantic-font text-3xl md:text-4xl font-bold text-rose-600 mb-6 text-center">

&nbsp;                   Happy Valentine's Day! 💝

&nbsp;               </h2>

&nbsp;               

&nbsp;               <div class="bg-gradient-to-r from-pink-50 to-rose-50 rounded-2xl p-6 md:p-8 border-l-4 border-rose-400">

&nbsp;                   <p class="text-gray-700 leading-relaxed text-lg md:text-xl text-center italic romantic-font">

&nbsp;                       "Hey miss nurse happy valentines day I know saglitan palang ang ating pagsasama pero andito ako willing padin na kilalanin ka ng buong buo at aantayin ko yung araw na papayagan mo na akong ligawan ka take care always wag mo hahayaan sarili mo lagi"

&nbsp;                   </p>

&nbsp;               </div>

&nbsp;               

&nbsp;               <div class="mt-8 flex justify-center gap-4">

&nbsp;                   <div class="flex items-center gap-2 text-rose-500 bg-rose-100 px-4 py-2 rounded-full">

&nbsp;                       <i data-lucide="heart" class="w-4 h-4 fill-rose-500"></i>

&nbsp;                       <span class="font-medium text-sm">With Love</span>

&nbsp;                   </div>

&nbsp;                   <div class="flex items-center gap-2 text-pink-500 bg-pink-100 px-4 py-2 rounded-full">

&nbsp;                       <i data-lucide="clock" class="w-4 h-4"></i>

&nbsp;                       <span class="font-medium text-sm">Willing to Wait</span>

&nbsp;                   </div>

&nbsp;               </div>

&nbsp;               

&nbsp;               <div class="mt-6 text-center">

&nbsp;                   <p class="text-rose-400 text-sm">You made me the happiest person today! 🌹</p>

&nbsp;               </div>

&nbsp;           </div>

&nbsp;       </div>

&nbsp;   </div>



&nbsp;   <script>

&nbsp;       let noClickCount = 0;

&nbsp;       let yesScale = 1;

&nbsp;       let noScale = 1;

&nbsp;       

&nbsp;       // Initialize Lucide icons

&nbsp;       lucide.createIcons();

&nbsp;       

&nbsp;       function handleNo() {

&nbsp;           noClickCount++;

&nbsp;           const yesBtn = document.getElementById('yes-btn');

&nbsp;           const noBtn = document.getElementById('no-btn');

&nbsp;           const hintText = document.getElementById('hint-text');

&nbsp;           

&nbsp;           // Make Yes button bigger

&nbsp;           yesScale = Math.min(yesScale + 0.25, 3); // Cap at 3x size

&nbsp;           yesBtn.style.transform = `scale(${yesScale})`;

&nbsp;           

&nbsp;           // Make No button smaller

&nbsp;           noScale = Math.max(noScale - 0.1, 0.5); // Min 0.5x size

&nbsp;           noBtn.style.transform = `scale(${noScale})`;

&nbsp;           

&nbsp;           // Change No button text based on clicks

&nbsp;           const noTexts = \["No", "Really?", "Sure?", "Think again!", "Last chance!", "Please?", "Don't go!"];

&nbsp;           if (noClickCount < noTexts.length) {

&nbsp;               noBtn.innerHTML = `<i data-lucide="x" class="w-4 h-4"></i> ${noTexts\[noClickCount]}`;

&nbsp;               lucide.createIcons();

&nbsp;           }

&nbsp;           

&nbsp;           // Show hint text after first click

&nbsp;           if (noClickCount === 1) {

&nbsp;               hintText.style.opacity = '1';

&nbsp;               hintText.textContent = "The 'Yes' button seems to be growing... 🤔";

&nbsp;           } else if (noClickCount >= 3) {

&nbsp;               hintText.textContent = "Just say Yes already! 💕";

&nbsp;               hintText.classList.add('font-bold');

&nbsp;           }

&nbsp;           

&nbsp;           // If clicked too many times, make No button run away (random position)

&nbsp;           if (noClickCount >= 5) {

&nbsp;               const randomX = (Math.random() - 0.5) \* 200;

&nbsp;               const randomY = (Math.random() - 0.5) \* 100;

&nbsp;               noBtn.style.transform = `scale(${noScale}) translate(${randomX}px, ${randomY}px)`;

&nbsp;               

&nbsp;               // Add funny message

&nbsp;               if (noClickCount === 5) {

&nbsp;                   hintText.textContent = "Catch me if you can! 😜 (Just click Yes!)";

&nbsp;               }

&nbsp;           }

&nbsp;       }

&nbsp;       

&nbsp;       function handleYes() {

&nbsp;           const questionContainer = document.getElementById('question-container');

&nbsp;           const successContainer = document.getElementById('success-container');

&nbsp;           

&nbsp;           // Fade out question

&nbsp;           questionContainer.style.opacity = '0';

&nbsp;           questionContainer.style.transform = 'scale(0.8)';

&nbsp;           questionContainer.style.transition = 'all 0.5s ease-out';

&nbsp;           

&nbsp;           setTimeout(() => {

&nbsp;               questionContainer.style.display = 'none';

&nbsp;               successContainer.classList.remove('hidden');

&nbsp;               

&nbsp;               // Re-initialize icons for the new content

&nbsp;               lucide.createIcons();

&nbsp;               

&nbsp;               // Create confetti effect

&nbsp;               createConfetti();

&nbsp;           }, 500);

&nbsp;       }

&nbsp;       

&nbsp;       function createConfetti() {

&nbsp;           const colors = \['#f43f5e', '#ec4899', '#fbbf24', '#f472b6', '#fb7185'];

&nbsp;           const container = document.body;

&nbsp;           

&nbsp;           for (let i = 0; i < 50; i++) {

&nbsp;               setTimeout(() => {

&nbsp;                   const confetti = document.createElement('div');

&nbsp;                   confetti.style.position = 'fixed';

&nbsp;                   confetti.style.width = '10px';

&nbsp;                   confetti.style.height = '10px';

&nbsp;                   confetti.style.backgroundColor = colors\[Math.floor(Math.random() \* colors.length)];

&nbsp;                   confetti.style.left = Math.random() \* 100 + 'vw';

&nbsp;                   confetti.style.top = '-10px';

&nbsp;                   confetti.style.borderRadius = '50%';

&nbsp;                   confetti.style.zIndex = '9999';

&nbsp;                   confetti.style.pointerEvents = 'none';

&nbsp;                   

&nbsp;                   const duration = Math.random() \* 3 + 2;

&nbsp;                   confetti.style.animation = `fall ${duration}s linear forwards`;

&nbsp;                   

&nbsp;                   container.appendChild(confetti);

&nbsp;                   

&nbsp;                   setTimeout(() => confetti.remove(), duration \* 1000);

&nbsp;               }, i \* 50);

&nbsp;           }

&nbsp;       }

&nbsp;       

&nbsp;       // Add fall animation dynamically

&nbsp;       const style = document.createElement('style');

&nbsp;       style.textContent = `

&nbsp;           @keyframes fall {

&nbsp;               to {

&nbsp;                   transform: translateY(100vh) rotate(360deg);

&nbsp;                   opacity: 0;

&nbsp;               }

&nbsp;           }

&nbsp;       `;

&nbsp;       document.head.appendChild(style);

&nbsp;   </script>

</body>

</html>

