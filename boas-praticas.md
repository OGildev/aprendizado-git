
# Boas práticas no versionamento de código no Git e GitHub

1 - Quando realizar o git clone do repositório remoto para o repositório local do código da empresa,
sempre iniciar criando uma Branch para trabalhar em suas tasks. Dessa forma, é evitado alterações na branch master / main

2 - Criar Pull Requests enxutos a fim de que resolvam apenas um problema / bug especíico. 
Não subir várias alterações em regras de negócio do código de uma vez, caso seja gerado um bug em uma das alterações, será muito mais difícil encontrar qual feature estaria com erro. 

3 - Nomenclatura das branches: Sempre manter um padrão nos nomes das branches. Por exemplo,
no desenvolvimento de uma melhoria / feature inicializar sempre com: feature/sistema-login.
Caso seja correção de um bug em produção: fix/bug-duplicidade-campos-telacadastro
