Welcome to the ggyul wiki!

Mimic Carrot application

변수명 규칙 : -

DB명 규칙 : 소문자 + _ 조합

DB Entity

<img width="784" height="634" alt="Screenshot 2026-03-25 at 6 53 47 PM" src="https://github.com/user-attachments/assets/955f6830-d221-4929-9511-16ee1f19f5d2" />

### Product Entity


product_id(number)


city (String)


location_name (String)


city_name (String)


product_qulity (Number) (0: Best / 1: Normal / 2: Low)


sell_free (Boolean)


year_buy (Number)


price (Number)


date_avaliable (Date)


user_id (Number)



### User


user_id(Number)


email (String)


password (String)


first_name (String)


last_name (String)


birth_date (Date)


admin(String)



### Message


sender_id (String)


receiver_id (String)

product_id (String)


creation_time (Date)


content (String)




### Favourite Entity


product_id (Number)


user_id (Number)

