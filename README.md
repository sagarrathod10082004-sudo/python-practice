Step 1: Programming aur Python kya hai?

Computer sirf 0 aur 1 samajhta hai. Hum Python mein English jaisa code likhte hain, aur ek interpreter use line by line computer ki bhasha mein badal kar chalata hai. Bas itna yaad rakho: Python mein aap code likhte ho, interpreter use chalata hai.

Step 2: Pehla program, print()
python
print("Hello World")

Is ek line ko todke samjho:

print ka matlab: screen par dikhao.
( ) ke andar wo cheez jo dikhani hai.
" " quotes ke andar jo text hota hai use string kehte hain. Text hamesha quotes mein likhna hai.

Output: Hello World

Ab ek se zyada cheezein dikhani hon to comma lagao:

python
print("Python", "is", "fun")
print(10 + 5)

Output:

Python is fun
15

Dhyan do: "Python" quotes mein hai (text), lekin 10 + 5 quotes mein nahi hai, isliye Python ne use calculate kar diya. Agar print("10 + 5") likhte to bas 10 + 5 text print hota.

Step 3: Variables

Variable ek dabba (box) hai jisme hum value rakhte hain aur us par naam likh dete hain.

python
name = "Sagar"
age = 22
price = 25.99

Line by line:

name = "Sagar"  #: ek dabba banao jiska naam name hai, aur usme text Sagar daal do.
age = 22        #: dabba age, usme number 23.
price = 25.99:  #dabba price, us me decimal number.
= ka matlab "barabar" nahi, balki "right wali value left wale naam mein daal do".

Ab use karo:
python
print(name)
print(age)
print(price)

Output: 
Sagar,
23, 
25.99 

Dhyan do: print(name) mein quotes nahi hain, kyunki hume dabbe ke andar ki value chahiye. Agar print("name") likhte to bas text name print hota.

Value baad mein badal bhi sakti hai:

python
age = 23
age = 24
print(age)

Output: 24. Naya dabba nahi bana, usi age ki value update ho gayi.

Step 4: Variable ke naam ke rules

Naam kuch bhi nahi rakh sakte, ye rules hain:

Rule	Sahi	Galat
Letters, digits, _ chalega	my_age, num1	my-age, my age
Digit se shuru nahi	variable1	1variable
Keyword nahi (if, for, while...)	count	for
Capital aur small alag hote hain	age aur Age do alag variables	

Tip: naam aisa rakho jisse pata chale usme kya hai, jaise student_name, disk_usage.

Step 5: Data Types

Har value ka ek type hota hai:

Type	Matlab	Example
int	poora number	age = 23
float	decimal number	pi = 3.14
str	text (quotes mein)	name = "Sagar"
bool	sirf True ya False	is_adult = True
NoneType	khaali, koi value nahi	x = None

Type check karne ke liye type():

python
age = 22
print(type(age))

Output: <class 'int'>

Important: True, False, None ka pehla letter capital hota hai. true likhoge to error aayega.

Ab aapka kaam (5 minute)

Apne VS Code mein ye khud type karo (copy-paste nahi) aur run karo:

python
my_name = "Sagar"
my_age = 22
my_height = 5.8
is_student = True
none = None

print(my_name)
print(my_age)
print(my_height)
print(is_student)
print(none)

print(type(my_name))
print(type(my_age))
print(type(my_height))
print(type(is_student))
print(type(None))

Output:
Sagar
22
5.8
True
None

Output:
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
<class 'NoneType'>

Part 2: Operators. Aap Day 1 mein inhe pehle dekh chuke ho, isliye ye revision + naya, line by line.

Operator ek symbol hai jo values par koi kaam karta hai. Jin values par kaam hota hai unhe operands kehte hain. Jaise 10 + 3 mein + operator hai aur 10, 3 operands hain.

Operators ke 4 type hain: Arithmetic, Comparison, Assignment, Logical.

1. Arithmetic Operators (calculation)
python
a, b = 10, 3

Ye ek line mein do variables ban gaye: a = 10 aur b = 3.

python
print(a + b)    # 13      jodna
print(a - b)    # 7       ghatana
print(a * b)    # 30      guna
print(a / b)    # 3.3333333333333335   divide
print(a % b)    # 1       remainder (bacha hua)
print(a ** b)   # 1000    power (10 ki power 3)

Samjho:

/ ka jawab hamesha float aata hai. 10 / 2 bhi 5.0 dega, 5 nahi.
% division ke baad bacha hua hissa batata hai. 10 mein 3 teen baar jata hai (9), bachta 1. Isliye 10 % 3 = 1.
** power hai. 2 ** 3 matlab 2 × 2 × 2 = 8.
Bonus: // poora hissa deta hai bina decimal ke. 10 // 3 = 3. (Ye lecture mein nahi, par aapke document mein hai.)

Kaam kahan aata hai: % se pata chalta hai number even hai ya odd. n % 2 == 0 ho to even.

2. Comparison Operators (tulna)

Inka jawab hamesha True ya False hota hai.

python
a, b = 10, 3
print(a == b)   # False   barabar hai?
print(a != b)   # True    barabar nahi hai?
print(a > b)    # True    bada hai?
print(a < b)    # False   chhota hai?
print(a >= b)   # True    bada ya barabar?
print(a <= b)   # False   chhota ya barabar?

Sabse bada dhyan: = aur == alag hain.

= ka matlab: value daalo (a = 10)
== ka matlab: kya ye barabar hai? (a == 10)

Beginners yahin sabse zyada galti karte hain.

3. Assignment Operators (variable update karne ke shortcut)
python
num = 10
num += 5      # num = num + 5     → 15
print(num)
num *= 2      # num = num * 2     → 30
print(num)
num -= 10     # num = num - 10    → 20
print(num)
num **= 2     # num = num ** 2    → 400
print(num)

Har line mein Python pehle num ki abhi wali value leta hai, usme kaam karta hai, aur nayi value wapas num mein rakh deta hai. Isliye har step ke baad num badalta jata hai.

Output: 15, 30, 20, 400.

4. Logical Operators (conditions jodna)
Operator	Kab True
and	dono conditions True ho
or	kam se kam ek True ho
not	ulta kar deta hai
python
a, b = True, False
print(a and b)             # False
print(a or b)              # True
print(not a)               # False
print((5 > 3) and (2 > 1)) # True

Part 3, Step 1: Type Conversion (Python khud badalta hai)
python
a, b = 1, 2.0
total = a + b
print(total)

Output: 3.0

Line by line:

a ek int hai (1) aur b ek float hai (2.0).
Python ne a ko chupke se 1.0 bana diya, kyunki int ko float mein badalna safe hai.
Isliye jawab float aaya: 3.0, 3 nahi.

Isse implicit conversion kehte hain (Python apne aap karta hai).

Ab ye dekho:

python
a, b = 1, "2"
total = a + b

Isme error aayega: TypeError: unsupported operand type(s) for +: 'int' and 'str'.

Kyun? 1 number hai aur "2" text hai (quotes ke andar). Python number aur text ko jod nahi sakta, kyunki use samajh nahi aata ki aap 3 chahte ho ya "12". Yahi error aapko pehle average wale code mein aaya tha. 😄

Is error ko theek karne ke liye aap khud type badalte ho, jo Type Casting hai. Wo Step 2 mein.

Bilkul sahi, jaisa hona chahiye tha wahi hua. ✅

Pehla code (1 aur 2.0) chal gaya aur 3.0 diya.
Doosre code (1 aur "2") mein error aaya.

Matlab aapne error ko khud dekha aur samjha, aur yahi seekhna hai. Ab uska ilaaj seekhte hain.

Step 2: Type Casting (aap khud type badalte ho)

Error is wajah se aaya tha ki "2" text hai. Ise number banane ke liye int() lagate hain:

python
a, b = 1, "2"
c = int(b)
total = a + c
print(total)

Output: 3

Line by line:

a, b = 1, "2": a number hai, b text hai.
c = int(b): "2" (text) ko 2 (number) mein badal kar c mein rakha. b khud waisa hi rehta hai.
total = a + c: ab dono number hain, to jod ho gaya.
print(total): 3 aaya.

Isse explicit conversion kehte hain (aap khud karte ho). Aur ye hi cheez type casting hai.

Kaun si function kya karti hai
Function	Kaam	Example	Result
int()	poora number banata hai	int("25")	25
float()	decimal number banata hai	float(5)	5.0
str()	text banata hai	str(100)	"100"
bool()	True/False banata hai	bool(1)	True

str() ka ek kaam: text aur number ko jodna ho to number ko text bana do.

python
age = 22
print("I am " + str(age) + " years old")

Output: I am 22 years old

Bina str(age) ke yahan wahi TypeError aata.

Ek zaroori baat: value suitable honi chahiye. int("25") chalega, par int("hello") error dega, kyunki "hello" ko number nahi bana sakte.

Ab khud try karo

Ye 3 chhote code type karke run karo:

python
print(int("25") + 5)
print(float(5))
print(str(100) + "%")

Output: 
30
5.0
100%

Teeno output sahi aaye ✅, aur aapne pehla I am 22 years old wala code bhi chala diya.

int("25") + 5 → 30, kyunki "25" text pehle number 25 bana, phir 5 jud gaya.
float(5) → 5.0, kyunki poora number decimal wala ban gaya.
str(100) + "%" → 100%, kyunki 100 text ban gaya, to uske saath "%" text jud sakta hai.

Ab jo aapne seekha, wo asli kaam input() mein aata hai. Isi wajah se aapko pehle error aaya tha.

Step 3: input()
python
name = input("Enter your name: ")
print("Hello,", name)

Line by line:

input("Enter your name: ") screen par ye sawal dikhata hai aur user ke type karne ka intezaar karta hai.
User jo type karta hai (jaise Aman) wo name variable mein chala jata hai.
print("Hello,", name) se Hello, Aman aata hai.

Sabse zaroori baat: input() hamesha text (string) deta hai.

python
x = input("Enter a number: ")
print(type(x))

Aap 10 type karo, tab bhi <class 'str'> aayega. Python ke liye wo "10" text hai. Isliye jab number chahiye, casting lagate hain:

python
age = int(input("Enter your age: "))
print("Next year you will be", age + 1)

Yahan input() pehle text deta hai, aur int() use turant number bana deta hai. Isliye age + 1 chal jata hai.

Decimal chahiye to float():

python
price = float(input("Enter the price: "))
print("Price with 10% tax:", price * 1.1)

Agar 50 daalo to 55.00000000000001 aayega. Ye float ki normal choti si galti hai. round(price * 1.1, 2) se 2 decimal tak dikhega.

Yaad rakhne ka formula
Kya chahiye	Kaise likho
Text (naam, city)	input("...")
Poora number	int(input("..."))
Decimal number	float(input("..."))
Ab Lecture 1 ke practice sawal

Ab aap ye sab kar sakte ho. Ek-ek karke try karo:

Q1. Do numbers input lo aur unka sum print karo.
Q2. Square ki side input lo (float) aur area print karo.
Q3. Do float numbers input lo aur average print karo. (Aapne ye pehle kiya, ab sahi tarah se likhna.)
Q4. Do integers a aur b input lo. Print karo True agar a >= b, warna False.

