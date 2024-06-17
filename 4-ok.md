def mudar_letras_para(s):
 return ''.join(map(lambda c: '#' if c.isalpha() else c, s))
nova = input('digite uma frase:')
velha = mudar_letras_para(nova)
print(velha)



ou 


import re
fraze = ('Faça um programa que lê uma frase:')
mai = '[a-zA-Z]'
substitui = re.sub(mai, '#', fraze)
print(substitui)