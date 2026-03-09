<div class="aurora-container">
    <div class="aurora aurora-1"></div>
    <div class="aurora aurora-2"></div>
    <div class="aurora aurora-3"></div>
    <div class="aurora aurora-4"></div>
</div>

<div id="three-canvas" class="fixed top-0 left-0 w-full h-full z-[-1]"></div>

<div class="fixed top-5 left-1/2 -translate-x-1/2 w-1/2 max-w-sm h-2 bg-white/10 rounded-full backdrop-blur-sm">
    <div id="progress-bar" class="h-full bg-gradient-to-r from-pink-500 to-red-500 rounded-full" style="width: 20%;"></div>
</div>

<main class="relative flex flex-col items-center justify-center min-h-screen p-4 overflow-hidden">
    
    <!-- Step 1 -->
    <div id="step-1" class="step text-center p-8 rounded-2xl glass-card w-full max-w-md">
        <div class="text-6xl mb-4 animate-pulse">❤️</div>
        <h1 class="text-4xl md:text-5xl font-bold mb-4 heading-gradient">Hey Beautiful,</h1>
        <p class="mb-8">I built a little world for you, just to bring a smile to your face on your special day.</p>
        <button class="next-btn pill-button text-white font-bold py-3 px-8 rounded-full transition-transform transform hover:scale-105 active:scale-95" data-step="1">Let's Begin</button>
    </div>

    <!-- Step 2 -->
    <div id="step-2" class="step absolute text-center p-8 rounded-2xl glass-card w-full max-w-md hidden">
        <div class="text-6xl mb-4">🎉</div>
        <h1 class="text-4xl md:text-5xl font-bold mb-4 heading-gradient">Happy Birthday!</h1>
        <p class="mb-8">Another year of you making the world brighter. Your existence is a gift, and I'm so lucky to witness it.</p>
        <button class="next-btn pill-button text-white font-bold py-3 px-8 rounded-full transition-transform transform hover:scale-105 active:scale-95" data-step="2">There's more...</button>
    </div>

    <!-- Step 3 -->
    <div id="step-3" class="step absolute p-8 rounded-2xl glass-card w-full max-w-lg hidden">
        <h1 class="text-3xl md:text-4xl font-bold mb-6 text-center heading-gradient">A Few Things I Adore About You</h1>
        <div class="grid grid-cols-2 gap-4">
            <div class="col-span-2 p-4 bg-white/5 rounded-xl">
                <h2 class="font-bold text-lg mb-1">✨ Your Unmatched Kindness</h2>
                <p class="text-sm">The genuine warmth you show to everyone is something truly rare and beautiful.</p>
            </div>
            <div class="p-4 bg-white/5 rounded-xl">
                <h2 class="font-bold text-lg mb-1">😊 That Smile</h2>
                <p class="text-sm">It's a work of art.</p>
            </div>
            <div class="p-4 bg-white/5 rounded-xl col-span-2">
                <h2 class="font-bold text-lg mb-1">🌟 Your Radiant Spirit</h2>
                <p class="text-sm">Your passion for life is infectious. Being around you makes everything feel more exciting and possible.</p>
            </div>
        </div>
        <div class="text-center mt-6">
            <button class="next-btn pill-button text-white font-bold py-3 px-8 rounded-full transition-transform transform hover:scale-105 active:scale-95" data-step="3">Remember this?</button>
        </div>
    </div>

    <!-- Step 4 -->
    <div id="step-4" class="step absolute text-center p-8 rounded-2xl glass-card w-full max-w-md hidden">
        <h1 class="text-4xl md:text-5xl font-bold mb-6 heading-gradient">That One Time...</h1>
        <div class="polaroid-container relative w-64 h-72 mx-auto mb-6">
            <div class="polaroid bg-white p-4 pb-14 rounded-md shadow-lg transform -rotate-3">
                <img src="https://i.ibb.co/6Z6XgCg/crush.webp" alt="Shared Memory" class="w-full h-full object-cover">
                <p class="absolute bottom-4 left-4 font-serif text-black">Our favorite memory.</p>
            </div>
        </div>
        <p class="mb-8">Every moment with you feels like a scene from a movie I'd watch on repeat.</p>
        <button class="next-btn pill-button text-white font-bold py-3 px-8 rounded-full transition-transform transform hover:scale-105 active:scale-95" data-step="4">One last thing...</button>
    </div>

    <!-- Step 5 -->
    <div id="step-5" class="step absolute text-center p-8 rounded-2xl glass-card w-full max-w-md hidden">
        <div class="text-6xl mb-4">🎂</div>
        <h1 class="text-4xl md:text-5xl font-bold mb-4 heading-gradient">My Wish For You</h1>
        <p class="mb-8">May the next year bring you all the love, success, and pure happiness you so rightfully deserve. May your dreams soar higher than ever.</p>
        <div id="final-message" class="text-2xl font-bold my-4 opacity-0">Happy Birthday, my crush! ❤️</div>
        <button id="celebrate-btn" class="pill-button text-white font-bold py-3 px-8 rounded-full transition-transform transform hover:scale-105 active:scale-95">Celebrate!</button>
    </div>
    
</main>

<script type="module">
    import * as THREE from 'three';

    let scene, camera, renderer, hearts = [];

    function initThree() {
        scene = new THREE.Scene();
        camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        renderer = new THREE.WebGLRenderer({ alpha: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.getElementById('three-canvas').appendChild(renderer.domElement);

        camera.position.z = 5;

        const heartShape = new THREE.Shape();
        heartShape.moveTo( 25, 25 );
        heartShape.bezierCurveTo( 25, 25, 20, 0, 0, 0 );
        heartShape.bezierCurveTo( -30, 0, -30, 35, -30, 35 );
        heartShape.bezierCurveTo( -30, 55, -10, 77, 25, 95 );
        heartShape.bezierCurveTo( 60, 77, 80, 55, 80, 35 );
        heartShape.bezierCurveTo( 80, 35, 80, 0, 50, 0 );
        heartShape.bezierCurveTo( 35, 0, 25, 25, 25, 25 );

        const extrudeSettings = { depth: 8, bevelEnabled: true, bevelSegments: 2, steps: 2, bevelSize: 1, bevelThickness: 1 };
        const geometry = new THREE.ExtrudeGeometry( heartShape, extrudeSettings );
        
        for (let i = 0; i < 25; i++) {
            const material = new THREE.MeshStandardMaterial({ color: new THREE.Color(`hsl(${330 + Math.random() * 30}, 100%, 75%)`) });
            const heart = new THREE.Mesh(geometry, material);
            heart.position.set((Math.random() - 0.5) * 10, (Math.random() - 0.5) * 10, (Math.random() - 0.5) * 10);
            heart.scale.set(0.01, 0.01, 0.01);
            heart.rotation.set(Math.random() * Math.PI, Math.random() * Math.PI, Math.random() * Math.PI);
            heart.userData.vx = (Math.random() - 0.5) * 0.001;
            heart.userData.vy = (Math.random() - 0.5) * 0.001;
            hearts.push(heart);
            scene.add(heart);
        }

        const light = new THREE.DirectionalLight(0xffffff, 1);
        light.position.set(1, 1, 1);
        scene.add(light);
        const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
        scene.add(ambientLight);

        animate();
    }

    function animate() {
        requestAnimationFrame(animate);

        hearts.forEach(heart => {
            heart.position.x += heart.userData.vx;
            heart.position.y += heart.userData.vy;
            heart.rotation.x += 0.001;
            heart.rotation.y += 0.001;

            if(heart.position.x > 5 || heart.position.x < -5) heart.userData.vx *= -1;
            if(heart.position.y > 5 || heart.position.y < -5) heart.userData.vy *= -1;
        });

        renderer.render(scene, camera);
    }
    
    window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
    });

    initThree();

    const progressBar = document.getElementById('progress-bar');
    const steps = document.querySelectorAll('.step');
    const nextBtns = document.querySelectorAll('.next-btn');
    let currentStep = 1;

    nextBtns.forEach(btn => {
        btn.addEventListener('click', () => {
            const nextStep = ++currentStep;
            if (nextStep <= steps.length) {
                transitionToStep(nextStep);
            }
        });
    });

    function transitionToStep(stepNum) {
        const currentStepEl = document.getElementById(`step-${stepNum - 1}`);
        const nextStepEl = document.getElementById(`step-${stepNum}`);

        gsap.to(currentStepEl, { opacity: 0, scale: 0.8, duration: 0.5, onComplete: () => {
            currentStepEl.classList.add('hidden');
        }});

        nextStepEl.classList.remove('hidden');
        gsap.fromTo(nextStepEl, { opacity: 0, scale: 0.8 }, { opacity: 1, scale: 1, duration: 0.5, delay: 0.3 });
        
        gsap.to(progressBar, { width: `${stepNum * 20}%`, duration: 0.8, ease: 'power2.inOut' });
    }

    // Polaroid effect
    const polaroidContainer = document.querySelector('.polaroid-container');
    polaroidContainer.addEventListener('mousemove', e => {
        const rect = polaroidContainer.getBoundingClientRect();
        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;
        const rotateX = (y / rect.height - 0.5) * -30;
        const rotateY = (x / rect.width - 0.5) * 30;

        gsap.to(polaroidContainer.querySelector('.polaroid'), {
            rotationX: rotateX,
            rotationY: rotateY,
            rotationZ: -3,
            transformPerspective: 1000,
            ease: "power1.out"
        });
    });

    polaroidContainer.addEventListener('mouseleave', () => {
        gsap.to(polaroidContainer.querySelector('.polaroid'), {
            rotationX: 0,
            rotationY: 0,
            rotationZ: -3,
            duration: 0.5,
            ease: "power1.out"
        });
    });

    // Celebrate button
    const celebrateBtn = document.getElementById('celebrate-btn');
    celebrateBtn.addEventListener('click', () => {
        gsap.to(celebrateBtn, { opacity: 0, y: 20, duration: 0.5, onComplete: () => celebrateBtn.style.display = 'none' });

        const finalMessage = document.getElementById('final-message');
        gsap.to(finalMessage, { opacity: 1, y: -20, duration: 1, ease: 'power2.out' });
        
        // Confetti
        const duration = 5 * 1000;
        const animationEnd = Date.now() + duration;
        const defaults = { startVelocity: 30, spread: 360, ticks: 60, zIndex: 0 };

        function randomInRange(min, max) {
          return Math.random() * (max - min) + min;
        }

        const interval = setInterval(function() {
          const timeLeft = animationEnd - Date.now();

          if (timeLeft <= 0) {
            return clearInterval(interval);
          }

          const particleCount = 50 * (timeLeft / duration);
          confetti(Object.assign({}, defaults, { particleCount, origin: { x: randomInRange(0.1, 0.3), y: Math.random() - 0.2 } }));
          confetti(Object.assign({}, defaults, { particleCount, origin: { x: randomInRange(0.7, 0.9), y: Math.random() - 0.2 } }));
        }, 250);

        // Hearts animation finale
        hearts.forEach(heart => {
            gsap.to(heart.position, {
                x: heart.position.x * 5,
                y: heart.position.y * 5,
                z: 10,
                duration: 5,
                ease: "power2.inOut"
            });
            gsap.to(heart.scale, {
                x: 0,
                y: 0,
                z: 0,
                duration: 5,
                ease: "power2.inOut"
            });
        });
    });
</script>
