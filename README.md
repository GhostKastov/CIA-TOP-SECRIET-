<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CIA | نظام الوصول الآمن</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { background-color: #050505; color: #fff; font-family: 'Courier New', Courier, monospace; overflow: hidden; }
        
        /* خلفية الشعار */
        .bg-agency {
            background: linear-gradient(rgba(0,0,0,0.85), rgba(0,0,0,0.85)), 
                        url('https://cdn.discordapp.com/attachments/982688185345798214/1477710755989164216/IMG-20260301-WA0002.jpg?ex=69a5c0e2&is=69a46f62&hm=c9420c7b9ba5ef9ac8aaf6137659b3e33481fab730c9578e64a85c0bebcf7e26&');
            background-size: cover; background-position: center;
        }

        /* شريط التحميل */
        .loader-bar { width: 0%; height: 2px; background: #c9a050; transition: width 3s linear; shadow: 0 0 10px #c9a050; }

        /* البصمة */
        .fingerprint-btn {
            width: 100px; height: 100px; border: 2px solid #333; border-radius: 50%;
            position: relative; cursor: pointer; transition: all 0.3s;
            display: flex; align-items: center; justify-content: center;
        }
        .scanning-line {
            position: absolute; width: 100%; height: 2px; background: #00ff41;
            top: 0; display: none; animation: scan 1.5s infinite;
        }
        @keyframes scan { 0% { top: 0; } 100% { top: 100%; } }

        .hidden-section { display: none; }
    </style>
</head>
<body class="bg-agency min-h-screen flex items-center justify-center">

    <div id="loading-screen" class="text-center w-full max-w-md p-8">
        <img src="https://cdn.discordapp.com/attachments/982688185345798214/1477710755989164216/IMG-20260301-WA0002.jpg?ex=69a5c0e2&is=69a46f62&hm=c9420c7b9ba5ef9ac8aaf6137659b3e33481fab730c9578e64a85c0bebcf7e26&" class="w-24 mx-auto mb-6 opacity-80">
        <div class="text-xs tracking-[0.3em] mb-4 text-[#c9a050]">INITIALIZING SECURE CONNECTION...</div>
        <div class="w-full bg-gray-900 h-[2px] mb-2"><div id="progress" class="loader-bar"></div></div>
        <div id="status" class="text-[10px] text-gray-500">جاري فحص بروتوكولات الأمان...</div>
    </div>

    <div id="fingerprint-screen" class="hidden-section text-center">
        <div class="mb-8 text-[#c9a050] text-sm tracking-widest uppercase">مطلوب التحقق من الهوية الحيوية</div>
        <div id="finger-btn" class="fingerprint-btn mx-auto active:scale-95">
            <div id="scanner" class="scanning-line"></div>
            <svg class="w-12 h-12 text-gray-600" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm1-12a1 1 0 10-2 0v4a1 1 0 00.293.707l2.828 2.829a1 1 0 101.415-1.415L11 9.586V6z" clip-rule="evenodd"></path></svg>
        </div>
        <p class="mt-6 text-xs text-gray-500">اضغط مطولاً لمدة 3 ثوانٍ للمسح الضوئي</p>
    </div>

    <div id="invitation-screen" class="hidden-section max-w-2xl p-10 bg-black/90 border border-yellow-900/30 text-right">
        <h2 class="text-2xl font-bold text-[#c9a050] mb-6">دعوة رسمية للانضمام للقطاع</h2>
        <p class="text-gray-300 leading-relaxed mb-8">
            بناءً على مراقبة دقيقة لنشاطك التقني الاستثنائي، تدعوك وكالة الاستخبارات المركزية للانضمام إلى صفوفها. نحن لا نبحث عن موظفين، بل نبحث عن "أشباح" رقمية قادرة على حماية المستقبل. <br><br>
            هل تقبل القسم والولاء للعمل خلف الستار؟
        </p>
        <div class="flex gap-4 justify-center">
            <button onclick="acceptInvite()" class="bg-[#c9a050] text-black px-8 py-2 font-bold hover:bg-yellow-500 transition">أقبل الدعوة</button>
            <button onclick="rejectInvite()" class="border border-red-900 text-red-700 px-8 py-2 hover:bg-red-900/20 transition">أرفض</button>
        </div>
    </div>

    <div id="blocked-screen" class="hidden-section text-center">
        <h1 class="text-4xl font-bold text-red-900">تم رفض الوصول</h1>
        <p class="mt-4 text-gray-600">هذا الموقع مغلق الآن. حاول العودة بعد 24 ساعة.</p>
    </div>

    <script>
        // نظام الحظر 24 ساعة
        const blockTime = localStorage.getItem('cia_block');
        if (blockTime && Date.now() < blockTime) {
            document.body.innerHTML = document.getElementById('blocked-screen').innerHTML;
            document.body.classList.add('flex', 'items-center', 'justify-center');
        } else {
            startLoading();
        }

        function startLoading() {
            setTimeout(() => {
                document.getElementById('progress').style.width = '100%';
                setTimeout(() => {
                    document.getElementById('loading-screen').classList.add('hidden-section');
                    document.getElementById('fingerprint-screen').classList.remove('hidden-section');
                }, 3200);
            }, 500);
        }

        // منطق البصمة
        let timer;
        const fingerBtn = document.getElementById('finger-btn');
        const scanner = document.getElementById('scanner');

        fingerBtn.addEventListener('mousedown', startScan);
        fingerBtn.addEventListener('touchstart', startScan);
        fingerBtn.addEventListener('mouseup', stopScan);
        fingerBtn.addEventListener('touchend', stopScan);

        function startScan() {
            scanner.style.display = 'block';
            fingerBtn.style.borderColor = '#00ff41';
            timer = setTimeout(() => {
                document.getElementById('fingerprint-screen').classList.add('hidden-section');
                document.getElementById('invitation-screen').classList.remove('hidden-section');
            }, 3000); // 3 ثواني
        }

        function stopScan() {
            clearTimeout(timer);
            scanner.style.display = 'none';
            fingerBtn.style.borderColor = '#333';
        }

        function acceptInvite() {
            window.location.href = "https://discord.gg/YOUR_LINK_HERE"; // استبدل الرابط برابط الديسكورد الخاص بك
        }

        function rejectInvite() {
            const expiry = Date.now() + (24 * 60 * 60 * 1000);
            localStorage.setItem('cia_block', expiry);
            document.body.innerHTML = document.getElementById('blocked-screen').innerHTML;
        }
    </script>
</body>
</html>
