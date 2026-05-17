
# Boas práticas no versionamento de código no Git e GitHub

1 - Ao executar o comando git clone para clonar repositório remoto da empresa para o repositório local,
sempre iniciar criando uma Branch para trabalhar nas tasks. Dessa forma, é evitado alterações na branch master / main.

2 - Criar Pull Requests enxutos a fim de que resolvam apenas um problema / bug específico. 
Não subir várias alterações em regras de negócio do código de uma vez, caso seja gerado um bug em uma das alterações, será muito mais difícil encontrar qual feature estaria com erro. 

3 - Nomenclatura das branches: Sempre manter um padrão nos nomes das branches. Por exemplo,
no desenvolvimento de uma melhoria / feature inicializar sempre com: feature/sistema-login.
Caso seja correção de um bug em produção: fix/bug-duplicidade-campos-telacadastro
