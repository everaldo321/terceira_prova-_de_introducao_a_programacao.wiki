dna = ('AATCTGCAC')
complemento = {'A': 'T', 'T': 'A', 'C': 'G', 'G': 'C'}
uniao = ''.join(complemento[base] for base in dna)
print(uniao)
