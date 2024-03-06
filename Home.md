Regular Expression# 

## 1.Password
   
rx:[\w\s@-]+
ex:Anuja@2003

## 2.Date

rx:\d{4}/\d{2}/\d{2}
ex:2003/12/06

## 3.Address

rx:[\w\s.,/#-]+
ex:at.mahagoan,post.kshtremahuli,tel/dist.satara.


## 4.Mobile No

 rx:[0-9]{10}
 ex:5667890206

## 5.Work phone

 rx:\+?[0-9]{10,12}
 ex:+123456789012

## 6.Email Id

 rx:[\w@.]{10,50}
 ex:anuja@2003gmail.com

## 7.Username

 rx:[a-zA-Z0-9_]{3,20}
 ex:anuja_2003

## 8.Alphanumneric String

  rx:[a-zA-Z0-9]
  ex:anu12

## 9.age

  rx:[0-9.]
  ex:23.4

## 10.Java file

  rx:.+\.java
  ex:Hello.java