import math

a = int(input("Digite o valor de a: "))
b = int(input("Digite o valor de b: "))
c = int(input("Digite o valor de c: "))

# Ordena os lados para garantir que a seja o maior
lados = sorted([a, b, c], reverse=True)
a, b, c = lados

if a < b + c:
    s = (a + b + c) / 2
    area = math.sqrt(s * (s - a) * (s - b) * (s - c))
    print(f"Forma um triângulo. Área = {area:.2f}")
else:
    print("Não forma triângulo. Valores lidos:", a, b, c)
