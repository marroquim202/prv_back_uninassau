1. Qual a diferença entre `git init` e `git clone`? o git init cria um repositório novo do zero e o git clone copia um repositório já existente
2. O que faz o comando `git status`? Mostra o estado atual do repositório: quais arquivos foram modificados, quais estão na área de stage (prontos para commit) e quais ainda não foram rastreados.
3. Para que serve o `git add` antes do `git commit`? O git add seleciona quais alterações serão incluídas no próximo commit. Ele envia os arquivos para a área de stage.
4. Qual a diferença entre `git pull` e `git fetch`? git fetch: baixa as atualizações do repositório remoto, mas não altera seu código local.
git pull: baixa as atualizações e já faz a fusão (merge) com o seu branch atual.
5. O que é um branch e por que ele é usado? Um branch é uma ramificação do código. Ele permite trabalhar em novas funcionalidades ou correções sem afetar o código principal.
6. O que é um Pull Request no GitHub? É uma solicitação para que alterações feitas em um branch sejam revisadas e integradas a outro branch (geralmente o principal).
7. Explique a diferença entre branch de origem e branch de destino em um PR. Branch de origem: onde as alterações foram feitas.
Branch de destino: onde essas alterações serão aplicadas.
8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes? Ocorre um conflito de merge. O Git não consegue decidir automaticamente qual versão manter, então alguém precisa resolver manualmente.
9. Para que serve o arquivo `.gitignore`? Define quais arquivos ou pastas o Git deve ignorar, ou seja, não incluir no versionamento.
10. Qual é a função do `README.md` em um projeto? É o arquivo de documentação principal do projeto. Ele explica o que o projeto faz, como instalar, usar e outras informações importantes.