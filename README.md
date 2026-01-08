# Flash-cards
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Intermediate Algebra Flashcards</title>

<style>
    body{
        font-family: Arial, Helvetica, sans-serif;
        background: linear-gradient(135deg, #3b82f6, #9333ea);
        margin:0;
        padding:0;
        display:flex;
        flex-direction:column;
        align-items:center;
        min-height:100vh;
        color:white;
    }

    /* Title animation */
    h1{
        margin-top:25px;
        animation: fadeDrop 1.2s ease-out forwards;
        opacity:0;
    }

    @keyframes fadeDrop {
        0% {opacity:0; transform: translateY(-40px);}
        100% {opacity:1; transform: translateY(0);}
    }

    .cards{
        display:grid;
        grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
        gap:18px;
        width:90%;
        max-width:1000px;
        margin-top:35px;
    }

    .card{
        perspective:1000px;
    }

    .card-inner{
        position:relative;
        width:100%;
        padding-top:130px;
        transition: transform 0.6s ease;
        transform-style:preserve-3d;
    }

    .card:hover .card-inner{
        transform: rotateY(180deg);
    }

    .face{
        position:absolute;
        inset:0;
        backface-visibility:hidden;
        border-radius:14px;
        box-shadow: 0 10px 25px rgba(0,0,0,.25);
        display:flex;
        justify-content:center;
        align-items:center;
        padding:15px;
        text-align:center;
    }

    .front{
        background:#f9fafb;
        color:#111827;
        font-weight:700;
    }

    .back{
        background:#111827;
        color:#f9fafb;
        transform: rotateY(180deg);
        font-size:0.95rem;
    }
</style>
</head>

<body>

<h1>Intermediate Algebra Flashcards</h1>

<div class="cards">
    <div class="card">
        <div class="card-inner">
            <div class="face front">Solve: 3x + 5 = 20</div>
            <div class="face back">Subtract 5, divide by 3 → x = 5</div>
        </div>
    </div>

    <div class="card">
        <div class="card-inner">
            <div class="face front">Simplify: 2(x + 4)</div>
            <div class="face back">Distribute → 2x + 8</div>
        </div>
    </div>

    <div class="card">
        <div class="card-inner">
            <div class="face front">Solve: x² = 49</div>
            <div class="face back">x = ±7</div>
        </div>
    </div>

    <div class="card">
        <div class="card-inner">
            <div class="face front">Factor: x² + 5x + 6</div>
            <div class="face back">(x + 2)(x + 3)</div>
        </div>
    </div>

    <div class="card">
        <div class="card-inner">
            <div class="face front">Slope formula?</div>
            <div class="face back">m = (y₂ − y₁) / (x₂ − x₁)</div>
        </div>
    </div>

    <div class="card">
        <div class="card-inner">
            <div class="face front">Solve: 4(x − 2)=16</div>
            <div class="face back">Divide 4 → x − 2 = 4 → x = 6</div>
        </div>
    </div>

    <div class="card">
        <div class="card-inner">
            <div class="face front">Simplify: (3x)(2x)</div>
            <div class="face back">Multiply coefficients & variables → 6x²</div>
        </div>
    </div>

    <div class="card">
        <div class="card-inner">
            <div class="face front">Domain of √x?</div>
            <div class="face back">x ≥ 0</div>
        </div>
    </div>
</div>

</body>
</html>