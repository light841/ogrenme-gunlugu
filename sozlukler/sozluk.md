# Python'da Sözlükler (Dictionary)

## Nerede karşılaştım?
Programlama dersinde öğrencilerin adlarını notlarıyla eşleştirerek saklamak ve isme göre hızlıca not sorgulamak istediğimde sözlük veri yapısıyla karşılaştım.

## Ne öğrendim?
Python'da sözlükler verileri anahtar-değer (key-value) çiftleri hâlinde saklar ve süslü parantez `{}` ile tanımlanır. Yeni bir kayıt doğrudan `sozluk[anahtar] = deger` şeklinde eklenebilir, `get()` metodu ile bir anahtarın değeri hata almadan güvenli şekilde okunabilir.

## Örnek
```python
ogrenci_notlari = {"Ali": 85, "Ayse": 92}
ogrenci_notlari["Mehmet"] = 78

print("Ayse'nin notu:", ogrenci_notlari.get("Ayse"))
print("Tum kayitlar:", ogrenci_notlari)
```

## Kaynak
[Python Resmi Dokümantasyonu - Sözlükler](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)
