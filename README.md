# basic-calculator
The Python CLI Calculator is a simple, interactive tool for addition, subtraction, multiplication, division, modulus, and exponentiation. Built for beginners, it uses loops and conditionals, supports continuous calculations, and is easy to extend for GUI or advanced features.

⚙️ Features

✅ Addition (+)
✅ Subtraction (-)
✅ Multiplication (*)
✅ Division (/)
✅ Modulus (%)
✅ Exponentiation (**)
✅ Continuous operation until user exits
✅ Handles invalid operations with friendly messages
✅ Simple CLI interface — no external libraries needed

HOW TO RUN:

git clone https://github.com/yashjogani06-ux/python-calculator.git
cd python-calculator
python calculator.py

RUN THE CALCULATOR:
python calculator.py

while True:

     firstnum = int(input("enter first number : "))
     secondnum = int(input("enter second number : "))

     calc = input("what you want to do with numbers +,-,*,/,**,exit : ")
    
     if calc == '+':
        sum = firstnum + secondnum
        print("sum of 2 numbers is ", sum) 

     elif calc == '-':
        diff = firstnum - secondnum
        print("diff of 2 numbers is ", diff)
 

     elif calc == '*':
        multi = firstnum * secondnum
        print("multi of 2 numbers is ", multi)


     elif calc == '/':
        div = firstnum / secondnum
        print("div of 2 numbers is ", div)


     elif calc == '%':
        module = firstnum % secondnum
        print("module of 2 numbers is ", module)


     elif calc == '**':
        power = firstnum**secondnum
        print("your answer is ", power)

     elif calc.lower() == 'exit':
         print("exiting calculator,goodbye! ")
         break

     else :
        print("invalid values,please enter correct values and operations : ")

print("operation completed succesfully\nthank you")

🧩 Example Output
enter first number : 10
enter second number : 2
what you want to do with numbers +,-,*,/,%,**,exit : +
sum of 2 numbers is  12

👨‍💻 Author

Yash Jogani
Passionate about coding, AI, and practical Python projects
From Gujarat, India

Tags
#Python #CLI Calculator #Beginner Project #Arithmetic #Python Project #Coding Practice
