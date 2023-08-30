""
Spyder Editor

This is a temporary script file.
"""

#Ejercicios nivel 1

#1
'''
n1=int(input("Ingrese un numero entero: "))
n2=int(input("Ingrese otro numero entero: "))

if n1>n2:
    for i in range(n2,n1+1):
        print(i)
    
elif n2>n1:
    for i in range(n1,n2+1):
        print(i)

else:
    print("Los numeros son iguales :c")
    
'''

#2
'''
n1=int(input("Ingrese un numero entero: "))

for i in range(1,n1+1):
    if n1%i == 0:
        print(i)
        
'''
#3
'''
n1=int(input("Ingrese un numero entero: "))
suma=0
for i in range(1,n1):
    if n1%i == 0:
        suma+=i
        
if suma==n1:
    print(f"{n1} es un numero perfecto")
else:
    print(f"{n1} no es un numero perfecto")
    
'''
#4
'''
for i in range(10,100):
    if i%2==0:
        print(i)
'''
#5
'''
n1=int(input("Ingrese un numero entero: "))
n2=int(input("Ingrese otro numero entero: "))

suma=0

for i in range(n1+1):
    suma += n2*i
print("La suma es", suma)
'''

##6.	Determinar la suma y el promedio de 5 números ingresados por el usuario.
''''
n1=float(input("Ingrese un numero entero: "))
n2=float(input("Ingrese otro numero entero: "))
n3=float(input("Ingrese otro numero entero: "))
n5=float(input("Ingrese otro numero entero: "))
n4=float(input("Ingrese otro numero entero: "))

suma=n1+n2+n3+n4+n5
promedio=(suma/5)

print("La suma es ",suma,"y el promedio", promedio)

'''
#7.	Determinar el mayor numero de una lista de 5 números ingresados por el usuario

'''
n1=float(input("Ingrese un numero entero: "))
n2=float(input("Ingrese otro numero entero: "))
n3=float(input("Ingrese otro numero entero: "))
n5=float(input("Ingrese otro numero entero: "))
n4=float(input("Ingrese otro numero entero: "))

lista=[n1,n2,n3,n4,n5]
maxi=0
for i in lista:
    if i>maxi:
        maxi=i

print(maxi)
'''
#8.	Determinar el menor de los números impares de una lista de 5 números ingresados por el usuario.

'''
lista=[]
mini=10000
for i in range(5):
    n=int(input("Ingrese un numero entero: "))
    lista.append(n)
    
for i in lista:
    if i%2!=0:
        if mini>i:
            mini=i
        
print(mini)
'''
#9.	Mostrar los números terminados en 2 o en 4 de una lista de números ingresados por el usuario

lista=[]
for i in range(5):
    n=int(input("Ingrese un numero entero: "))
    lista.append(n)       


for i in lista:
    if i%10==2:
        print(i)
    if i%10==4:
        print(i)


  
