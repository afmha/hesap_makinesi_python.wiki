Python programımızda while döngüsünü kullanmamızın nedeni sürekli başa dönen ve kendini tekrarlayan bir hesap makinesi yapma isteğimizdi.
While kullanımı:
> while ( koşul ):
> 	komut_bloğu

While döngüsü True veya False olmak üzere değerler alır. True değerini aldığı zaman while döngüsünün içindeki komutlar çalıştırılır. False değerini aldığı zaman while döngüsü içindeki komutlar çalıştırılmaz.
Bizde bu özellikten yararlanarak programımızı yazdık. 
Hesap makinesinde bir işlem yapmak istediğiniz zaman sistem size otomatik olarak "Kaç kere kendini tekrar etsin: " sorusunu soruyor. Sizin buraya girdiğiniz değer ile sistemde yapılan işlem değeri aynı sayıya geldiği zaman while döngüsü False değeri alır ve durur. Bu aşamada programın 3. satırında yer alan While döngüsü True değerini aldığı için tekrar devreye girer.
Örnek bir While döngüsü:
> i = 1
>  while (i <= 10):
> 	print(i)
> 	i = i+1
Ekran çıktısı: 
_1_
_2_
_3_
_4_
_5_
_6_
_7_
_8_
_9_
_10_

Bu aşamada i değeri 11'e kadar 10'dan küçük veya eşit olduğu için while döngümüz True değeri aldı ve sürekli çalıştı. i değeri 11 e geldiği zaman while döngümüz False değeri aldı ve durdu. Mantık bu kadar basit. :+1: 

Şimdi gelelim sürekli çalışan bir program örneğine:
>  while (True):
>  	print("Seçim yapın: ")
>  	secim = input("\n [1] => Çıkış \n Seçim: ")
>  	if ( secim == 1):
>  		print(exit())
>  	else:
>  		print("Böyle bir seçenek yok.")

Not: Github Wiki sistemine daha alışamadım. Kodlardaki girintiler kaydı özür dilerim. :-(