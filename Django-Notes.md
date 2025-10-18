<h1>🎨 style.css Açıklaması</h1>

<p>Bu CSS dosyası <strong>The Hive</strong> web sitesinin görünümünü tanımlar. Her bölüm sayfanın farklı bir kısmına (navbar, hero, map, footer gibi) stil kazandırır. HTML sadece “ne var”ı belirlerken, CSS “nasıl görüneceğini” belirler.</p>

<hr>

<h2>1️⃣ <code>body</code> – Sayfanın Genel Ayarları</h2>
<pre><code>body {
    font-family: 'Poppins', sans-serif;
    background-color: #fffbee;
    margin: 0;
    padding: 0;
    color: #333;
}
</code></pre>
<ul>
<li><b>font-family</b>: Sayfa genelinde Poppins yazı tipini kullanır.</li>
<li><b>background-color</b>: Arka planı açık krem yapar (#fffbee).</li>
<li><b>margin/padding</b>: Tarayıcı varsayılan boşluklarını sıfırlar.</li>
<li><b>color</b>: Yazı rengini koyu gri (#333) yapar.</li>
</ul>

<hr>

<h2>2️⃣ <code>.navbar</code> – Üst Menü Çubuğu</h2>
<pre><code>.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #ffcc33;
    padding: 10px 40px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}
</code></pre>

<ul>
<li><b>display: flex</b> → Logo sola, linkler sağa hizalanır.</li>
<li><b>justify-content: space-between</b> → Aradaki mesafe eşitlenir.</li>
<li><b>box-shadow</b> → Hafif gölge efekti verir.</li>
<li><b>background-color</b> → Sarı zemin (#ffcc33).</li>
</ul>

<h3>Menü Linkleri</h3>
<pre><code>.navbar a {
    text-decoration: none;
    color: #333;
    margin: 0 10px;
    font-weight: bold;
}
.navbar a:hover {
    color: #805500;
}
</code></pre>
<p>Alt çizgi kaldırılır, yazılar kalın görünür. Üzerine gelince renk koyulaşır.</p>

<hr>

<h2>3️⃣ <code>.hero</code> – Karşılama Bölümü</h2>
<pre><code>.hero {
    text-align: center;
    padding: 80px 20px;
    background-color: #fff5cc;
}
</code></pre>
<p>Sayfa ortasında büyük bir başlık ve çağrı butonu içerir.</p>

<h3>Başlık ve Buton</h3>
<pre><code>.hero h1 {
    font-size: 2.5em;
    color: #444;
}

.cta {
    margin-top: 20px;
    padding: 12px 25px;
    font-size: 1em;
    background-color: #ffcc33;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}

.cta:hover {
    background-color: #ffd966;
}
</code></pre>
<ul>
<li><b>.cta</b>: "Call to Action" butonu — sarı, yuvarlatılmış köşeli.</li>
<li><b>hover</b>: Üzerine gelindiğinde rengi açılır.</li>
</ul>

<hr>

<h2>4️⃣ <code>.map</code> – Harita Kutusu</h2>
<pre><code>.map {
    text-align: center;
    padding: 50px;
}

#map-box {
    width: 80%;
    height: 300px;
    background-color: #f7e89f;
    margin: 0 auto;
    border-radius: 10px;
    line-height: 300px;
    color: #666;
    font-size: 1.2em;
}
</code></pre>
<ul>
<li><b>width: 80%</b>: Sayfanın %80’ini kaplar.</li>
<li><b>line-height</b>: Metni kutu içinde dikey ortalar.</li>
<li><b>background-color</b>: Açık sarı harita kutusu.</li>
</ul>

<hr>

<h2>5️⃣ <code>.tags</code> – Etiket Listesi</h2>
<pre><code>.tags {
    text-align: center;
    padding: 30px;
}

.tag-list span {
    display: inline-block;
    background-color: #ffec99;
    padding: 8px 15px;
    border-radius: 15px;
    margin: 5px;
    cursor: pointer;
}

.tag-list span:hover {
    background-color: #ffd966;
}
</code></pre>
<p>Etiketler baloncuk gibi görünür. Hover durumunda renk açılır.</p>

<hr>

<h2>6️⃣ <code>footer</code> – Alt Bilgi Alanı</h2>
<pre><code>footer {
    text-align: center;
    background-color: #ffcc33;
    padding: 10px;
    margin-top: 30px;
}
</code></pre>
<p>Sayfa sonundaki sarı alt bar. Ortalanmış metin içerir.</p>

<hr>

<h2>Özet Tablo</h2>
<table border="1" cellpadding="6">
<tr>
<th>Bölüm</th><th>CSS Sınıfı</th><th>Renk</th><th>Özellik</th>
</tr>
<tr>
<td>Gövde</td><td><code>body</code></td><td>#fffbee</td><td>Genel font ve renk</td>
</tr>
<tr>
<td>Üst Menü</td><td><code>.navbar</code></td><td>#ffcc33</td><td>Flex düzen, gölge</td>
</tr>
<tr>
<td>Ana Mesaj</td><td><code>.hero</code></td><td>#fff5cc</td><td>Ortalanmış başlık ve buton</td>
</tr>
<tr>
<td>Harita</td><td><code>#map-box</code></td><td>#f7e89f</td><td>Dikdörtgen kutu, ortalanmış</td>
</tr>
<tr>
<td>Etiketler</td><td><code>.tag-list span</code></td><td>#ffec99</td><td>Oval baloncuklar</td>
</tr>
<tr>
<td>Alt Bilgi</td><td><code>footer</code></td><td>#ffcc33</td><td>Alt çubuk</td>
</tr>
</table>
