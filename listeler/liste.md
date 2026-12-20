# Python'da Listeler ve Temel Metotlar

## Nerede karşılaştım?
Programlama dersinde birden fazla öğrenci notunu tek bir değişken altında tutup yönetmek ve ortalamasını hesaplamak istediğimde listelerle karşılaştım.

## Ne öğrendim?
Python'da listeler, birden fazla veriyi sıralı ve değiştirilebilir (mutable) bir şekilde saklamaya yarayan veri yapılarıdır. Köşeli parantez `[]` ile tanımlanırlar. `append()` ile listenin sonuna yeni eleman eklenebilir, `remove()` ile belirtilen eleman silinebilir ve `len()` fonksiyonu ile eleman sayısı öğrenilebilir.

## Örnek
```python
notlar = [75, 80, 90]
notlar.append(85)
notlar.remove(75)

print("Güncel liste:", notlar)
print("Eleman sayısı:", len(notlar))
print("Ortalama:", sum(notlar) / len(notlar))
```

## Kaynak
[Python Resmi Dokümantasyonu - Veri Yapıları](https://docs.python.org/3/tutorial/datastructures.html)
