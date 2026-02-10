<!--html kod başlangıç tagi-->
<html>
    <body>
<!--Web sayfası başlığı oluşturduk-->
        <h1>Mağazamıza Hoşgeldiniz!</h1>
        <!--Web sayfası paragraf oluşturduk-->
        <p>En iyi ürünleri en uygun fiyatlarla sunuyoruz.</p>
        <!--Web sayfası stil kodları-->
        <style>
            body {
                font-family: Times New Roman, serif;
                background-color: #f7f8d8;
                margin: 0;
                padding: 20px;
            }
            h1 {
                color: #333;
            }
            p {
                font-size: 16px;
                color: #666;
            }
        </style>
        <!--Web sayfası link oluşturduk-->
        <a href="mainpage.html">Anasayfa</a>

        <a href="signpage.html">Giriş Yapın</a>

        <a href="signuppage.html">Üyelik İşlemleri</a>
        <!--Web sayfası linklerin stil kodları-->
       
    <style>
        a {
            display: inline-block;
            margin: 10px 15px;
            padding: 10px 20px;
            background-color:#441212;
            color: rgb(255, 255, 255);
            text-decoration: none;
            border-radius: 5px;
            font-family: Arial, sans-serif;
            font-size: 14px;
            text-align: center;
            width:100px;
            border: 2px black solid;
        }
        a:hover {
            background-color: #c69595;
        }
           <!--Web sayfası checkbox stil kodları-->
    </style>
    <h4>Cinsiyetinizi Seçiniz:</h4>
    <input type="checkbox" id="checkbox1" name="vehicle1" value="controll">
    <label>Kadın</label><br>
    <input type="checkbox" id="checkbox2" name="vehicle2" value="controll">
    <label>Erkek</label><br>
    <style>
        input[type="checkbox"] {
            width: 20px;
            height: 20px;
            margin: 10px;
            color: black;
        }
    </style>
    <style type="text/css">
        #ulid {
            list-style-type:none;

        }
        
        #ulid li {
            float: none;
            margin-left: 20px;
            border:1px solid;
            text-align:center;
            background-color:#441212;
            
            
            width: 10px;
            
        }
        #ulid li a {
            font-family: Times New Roman;
            font-size: 15px;
            display:block;
            color:rgb(255, 255, 255);
            text-decoration: none;
        }
        

        #ulid li a:hover {
            background-color: #c69595;
            
        }
    </style>
    <!--Web sayfası liste oluşturduk-->
    <div>
        <ul id="ulid">
            <li><a href="category1.html">ÜST GİYİM</a></li>

            <li><a href="category2.html">ALT GİYİM</a></li>

            <li><a href="category3.html">AYAKKABI/TAKI</a></li>

        
        </ul>
    </div>
    <!--Web sayfası ürün görselleri ve açıklamaları-->
    <h2>
        İŞTE SİZLER İÇİN SEÇTİĞİMİZ ÜRÜNLER!
    </h2>
    <img src="https://f-sch-l.mncdn.com/livephotos/217/1158884499/1158884499-610-2.jpg"  width="200" height="200"> <p>Ürün Adı: Y Model Gold Kolye <br> Fiyat: 150 TL</p><input type="button" value="Sepete Ekle"><br><br>

    <img src="https://static.ticimax.cloud/37864/uploads/urunresimleri/marshall-orme-relaxed-gri-2-alt-ust-ta--6312-.jpg"  width="150" height="200"> <p>Ürün Adı: Erkek Eşofman Takımı <br> Fiyat: 250 TL</p><input type="button" value="Sepete Ekle">
<br><br>
    <img src="https://static.ticimax.cloud/43133/uploads/urunresimleri/buyuk/kontrast-parcali-spor-ayakkabi-beyaz-s-323-bd.jpg"  width="150" height="200"> <p>Ürün Adı: Kadın Spor Ayakkabı <br> Fiyat: 300 TL</p><input type="button" value="Sepete Ekle"><br><br>
    
    <!--Web sayfası arama çubuğu kodu-->
    <input type="text" name="text1" value="İstediğiniz Bir Ürün Mü Var?" weight="30">
    <input type="button" value="Ara">

    <!--Web sayfası için bilgilendirme başlığı tagi ekledik-->
    <h5> Ürünlerimizin hepsi son kaliteyle ve titizlikle hazırlanmıştır.
        Memnuniyetiniz bizim için önemlidir!
        "Sizlere Özel..."
    </h5>
    <!--Web sayfası fiyat listesi için table kodu ekledik-->
    <h3> Fiyat Listemiz Aşağıdaki Gibidir:</h3>
    <table>
        <tr>
            <th>Ürün Kategorisi</th>
            <th>Fiyat Aralığı (TL)</th>
        </tr>
        <tr>
            <td>Üst Giyim</td>
            <td>100 - 500</td>
        </tr>
        <tr>
            <td>Alt Giyim</td>
            <td>150 - 600</td>
        </tr>
        <tr>
            <td>Ayakkabı/Takı</td>
            <td>200 - 800</td>
        </tr>
        <!--Web sayfası tablo stil kodları-->
        <style>
            table {
                width: 50%;
                border-collapse: collapse;
                margin-top: 20px;
            }
            th, td {
                border: 1px solid #ddd;
                padding: 8px;
                text-align: left;
            }
            th {
                background-color: #c69595;
            }
        </style>
    </table>

    </body>
</html>
