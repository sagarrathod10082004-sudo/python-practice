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
price =         #25.99: dabba price, usme decimal number.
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

