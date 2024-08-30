# pwgv

`Pwgv(len_pw,  num_pw)`

+ `len_pw` – параметр создания количество знаков у пароля
+ `num_pw` – параметр создания количество паролей в списке

> __Поумалчанию__ парамет `len_pw` -> __8__, а у парамет `num_pw` -> __1__
# Генерация
### __Pwgv__`.pw_gen(low, upp, dig, pun)`

метод генерация паролей который выводит виде __списка__.

Подключения и совмещения символов для генераций паролей:
+ __Строки__ `low`(lower), `upp`(upper)
+ __Числа__ `dig`(digits)
+ __Спецсимволы__ `pun`(punctuation)

Код:
```python
pass = Pwgv(8, 1)
pass_l = pass.pw_gen(False, False)
print(pass_l)

```

Вывод пароль в список __без Числа__ и __Спецсимволы__:
```
['cjktzwYv']
```
> Поумалчанию у __ВСЕХ пораметров__ стоит на значения __True__
# Записи
$${\color{red}Натестировке}$$
> Текстовый дакумент имейт имя файла __password.txt__
### __Pwgv__`.pw_record()`

Пароль хранится в __текстовом документе__

Код:
```python
pass = Pwgv(8, 1)
pass_l = pass.pw_gen(False, False)
print(pass_l)
pass.pw_record()
```

Вывод рузультата в __текстовый документ__:
```
__NEW_PASSWORD__

bohXxHBE

```

### __Pwgv__`.points_record()`
Пароль и баллов хранит в __текстовом документе__

Код:
```python
pass = Pwgv(8, 1)
pass.pw_gen(False, False)
pass_poi_l = pass.points_chpw()
print(pass_poi_l)
pass.points_record()
```
Вывод рузультата в __текстовый документ__:
```
__NEW_PASSWORD_POINT__

DQGvNydi 1

```
> Прежде чем вызвать метод `.points_record()` нужно вызвать метод проверки `.points_chpw()`

### __Pwgv__`.percentage_record()`
Пароль, баллов и проценты хранит в __текстовом документе__

Код:
```python
pass = Pwgv(8, 1)
pass.pw_gen(dig=False, pun=False)
pass.points_chpw()
pass_perwl = pass.percent_pwgen()
print(pass_perwl)
pass.percentage_record()
```

Вывод рузультата в __текстовый документ__:
```
__NEW_PASSWORD_PERCENT__

AxVONnYj 12%

```
> Прежде чем вызвать метод `.percentage_record()` нужно вызвать метод проверки `.points_chpw()` и `.percent_pwgen()`
# Проверки
### __Pwgv.__`points_chpw()`
Проверяет пароль, выводит виде баллов и хранить вложенном списке
 
Код:
```python
pass = Pwgv(8, 1)
pass.pw_gen(False, False)
pass_poi_l = pass_l.points_chpw()
print(pass_poi_l)
```

Вывод:
```
[['DQGvNydi', 1]]
```

### __Pwgv.__`percent_pwgen()`
> Пржде чем использовать `percent_pwgen()` нужно вызвать метод `points_chpw()`

Проверяет пароль, выводит виде процентах и хранить вложенном списке

Код:
```python
pass = Pwgv(8, 1)
pass.pw_gen(False, False)
pass.points_chpw()
pass_per_l = pass_l.percent_pwgen()
print(pass_per_l)
```

Вывод:
```
[['AxVONnYj', 1, 12]]
```
