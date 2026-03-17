<!DOCTYPE html>
<html dir="rtl" lang="ku">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سایتێ بزنسا تە</title>
    <style>
        /* ل ڤێرە تو دشێی ڕەنگان بگۆهۆڕی دا ستایلی بگۆهۆڕی */
        :root {
            --primary-color: #2563eb; /* ڕەنگێ سەرەکی - دشێی بکەی ب زەق یان هەر ڕەنگەک */
            --dark-bg: #0f172a;
            --text-light: #f8fafc;
        }

        body {
            font-family: 'Segoe UI', sans-serif;
            margin: 0;
            background-color: #f1f5f9;
            color: #334155;
        }

        /* بەشێ سەرەکی (Header) */
        header {
            background-color: var(--dark-bg);
            color: white;
            padding: 60px 20px;
            text-align: center;
        }

        .hero-title { font-size: 2.5rem; margin-bottom: 10px; }

        /* پشکا زانیاریان کو کڕیار دێ تێدا نڤیسیت */
        .contact-section {
            max-width: 500px;
            margin: -40px auto 40px;
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }

        .input-group { margin-bottom: 15px; text-align: right; }
        
        label { display: block; margin-bottom: 5px; font-weight: bold; }

        input, textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            box-sizing: border-box; /* بۆ هندێ قەبارە تێک نەچیت */
        }

        .btn-send {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 15px;
            width: 100%;
            border-radius: 8px;
            font-size: 18px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn-send:hover { background-color: #1e40af; }

    </style>
</head>
<body>

    <header>
        <h1 class="hero-title">ناڤێ کۆمپانیا تە</h1>
        <p>ئەم باشترین خزمەتگوزاری پێشکێش دکەین</p>
    </header>

    <div class="contact-section">
        <h3>داخوازا خزمەتگوزاریێ بکە</h3>
        
        <div class="input-group">
            <label>ناڤێ تە:</label>
            <input type="text" placeholder="ناڤێ خۆ بنڤیسە...">
        </div>

        <div class="input-group">
            <label>ژمارا تەلەفۆنێ:</label>
            <input type="tel" placeholder="0750 XXX XXXX">
        </div>

        <div class="input-group">
            <label>پەیاما تە:</label>
            <textarea rows="4" placeholder="چ تە دڤێت؟"></textarea>
        </div>

        <button class="btn-send">فرێکرنا داخوازێ</button>
    </div>

</body>
</html>
