def substituir_ultima_ocorrencia(frase, antiga, nova):
    pos = frase.rfind(antiga)
    
    if pos != -1:
        nova_frase = frase[:pos] + nova + frase[pos + len(antiga):]
        return nova_frase
    else:

        return frase


frase = input("Frase: ")
antiga = input("String antiga: ")
nova = input("String nova: ")

# Fazer a substituição e imprimir o resultado
resultado = substituir_ultima_ocorrencia(frase, antiga, nova)
print("Resultado a ser impresso no programa principal:", resultado)

