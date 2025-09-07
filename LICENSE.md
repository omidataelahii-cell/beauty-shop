<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>فروشگاه آرایشی و بهداشتی</title>
<style>
    body { font-family: Arial, sans-serif; margin:0; padding:0; background:#fff; color:#333; }
    header { background:#f8c8d8; padding:20px; text-align:center; }
    nav a { margin:0 15px; text-decoration:none; color:#333; font-weight:bold; }
    .container { padding:20px; max-width:1200px; margin:auto; }
    .products { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:20px; }
    .product { border:1px solid #ddd; padding:15px; text-align:center; border-radius:10px; }
    .product img { width:100%; height:200px; object-fit:cover; border-radius:10px; }
    .product button { margin-top:10px; padding:10px 15px; background:#f8c8d8; border:none; border-radius:5px; cursor:pointer; }
    footer { background:#f8c8d8; padding:20px; text-align:center; margin-top:40px; }
</style>
</head>
<body>

<header>
    <h1>فروشگاه آرایشی و بهداشتی</h1>
    <nav>
        <a href="#home">خانه</a>
        <a href="#shop">فروشگاه</a>
        <a href="#about">درباره ما</a>
        <a href="#contact">تماس با ما</a>
    </nav>
</header>

<section id="home" class="container">
    <h2>محصولات ویژه</h2>
    <div class="products">
        <div class="product">
            <img src="https://via.placeholder.com/200" alt="محصول 1">
            <h3>کرم صورت</h3>
            <p>قیمت: 120,000 تومان</p>
            <button onclick="addToCart('کرم صورت',120000)">افزودن به سبد</button>
        </div>
        <div class="product">
            <img src="https://via.placeholder.com/200" alt="محصول 2">
            <h3>رژ لب</h3>
            <p>قیمت: 80,000 تومان</p>
            <button onclick="addToCart('رژ لب',80000)">افزودن به سبد</button>
        </div>
        <!-- محصولات بیشتر -->
    </div>
</section>

<section id="about" class="container">
    <h2>درباره ما</h2>
    <p>فروشگاه ما محصولات آرایشی و بهداشتی باکیفیت را با بهترین قیمت ارائه می‌دهد.</p>
</section>

<section id="contact" class="container">
    <h2>تماس با ما</h2>
    <p>شماره تماس: 09195926579</p>
    <form onsubmit="alert('پیام شما ارسال شد!'); return false;">
        <input type="text" placeholder="نام شما" required><br><br>
        <input type="email" placeholder="ایمیل شما" required><br><br>
        <textarea placeholder="پیام شما" required></textarea><br><br>
        <button type="submit">ارسال</button>
    </form>
</section>

<footer>
    <p>© 2025 فروشگاه آرایشی و بهداشتی</p>
</footer>

<script>
let cart = [];
function addToCart(name, price){
    cart.push({name, price});
    alert(name + " به سبد خرید اضافه شد!");
    console.log(cart);
}
</script>

</body>
</html>
