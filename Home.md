Bu derste Data klasörü oluşturarak içine veriler ekledik bu clasta listeleme ekleme ve tek ürün aratma komutlarını yazdık linq yardımı ile.
HomeContorllerse gelip productsViewModel'e şunları yazdık ProductRepository nokta dedim using ekledim clasımın usingi tam görünümü bu 
** var productsViewModel = new ProductViewModel**
**         {**
**            Products = ProductRepository.Products**
**         };**
**            return View(productsViewModel);**
bunlar viewe gitti viewde _producta gittim sadece resim yerini @Model.UrlImage yaptım dinamik olması için.
Daha sonra View componente gittim             return View(CategoryRepository.Categories); yazdım.


