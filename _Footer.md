# Інструкція користувача "Персонального помічника"

Персональний помічник допоможе Вам зберігати список Ваших контактів (телефон, email, дату народження, адресу),
робити нотатки та сортувати файли у вказаній директорії. 
Під час додавання або редагування інформації буде перевірятись правильного вводу
телефонного номеру, email та дати народження. 
За окремим запитом Помічник вміє виводити список контактів у котрих день народження приходиться протягом вказаної Вами кількості днів.
При створенні нотаток  можливо додавання ключових слів, за якими можно проводити сортування та пошук.
Сортування файлів у папці проводиться за типами файлів: аудіо-, відео-, документи, зображення, архіви, інше.
Повний список команд виводиться після вводу "?". 
Синтаксис кожної команди можливо переглянути задавши "?" через пробіл після команди.

# Повний синтаксис команд Помічника:

команда: синтаксис

*add* 
    add address: +a Name address 
    add address book: +ab Name phone(, phone, phone) 
    add birthday: +b Name YYYY-MM-DD 
    add email: +e Name email 
    add note: +n Note #tag(, #tag, #tag) 
backup: bak 

restore: res

change phone: =p Name old_phone new_phone

*delete* 
    delete address: -a Name address
    delete all records: --- YES 
    delete birthday: -b Name 
    delete email: -e Name email
    delete phone: -p Name phone
    delete user: - Name
export csv: e csv filename 

import csv: i csv filename 

list csv: l csv 

help: ? 

hello: hello

good bye: close | exit | q | quit

list versions: l v

next birthday: +nb number

*show*
    show csv: ?csv 
    show address: ?a Name
    show address book: list address book | lab 
    show birthday: ?b Name
    show csv: ?csv 
    show email: ?e Name
    show notes: ?n 
    show page: ?pg 
    show phone: ?p Name 
sorting files on folder: sorting path

to birthday: 2b
