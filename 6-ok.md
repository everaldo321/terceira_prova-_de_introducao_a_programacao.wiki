def sao_anagramas(str1, str2):
    str1 = str1.replace(" ", "").lower()
    str2 = str2.replace(" ", "").lower()

    str1_ordenado = ''.join(sorted(str1))
    str2_ordenado = ''.join(sorted(str2))

    return str1_ordenado == str2_ordenado

# Exemplo de uso
string1 = "Iracema"
string2 = "America"

if sao_anagramas(string1, string2):
    print(f'"{string1}" é um anagrama de "{string2}"')
else:
    print(f'"{string1}" não é um anagrama de "{string2}"')
