# DORFic — loja pública + painel GitHub

## Arquivos
- `index.html`: loja pública, somente leitura.
- `admin.html`: painel administrativo.
- `products.json`: banco de dados simples dos produtos.

## Configuração
1. Coloque os três arquivos na raiz do repositório `eusoulizpedro/shoepesite`, branch `main`.
2. Crie `products.json` com o conteúdo `[]` se ainda não existir.
3. Ative GitHub Pages para publicar a branch `main` e a pasta raiz.
4. Abra `https://eusoulizpedro.github.io/shoepesite/` para a loja.
5. Abra `https://eusoulizpedro.github.io/shoepesite/admin.html` para administrar.

## Token do GitHub
No GitHub, vá em Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
- Resource owner: sua conta.
- Repository access: Only select repositories → `shoepesite`.
- Repository permissions: Contents → Read and write.
- Não conceda outras permissões.
Cole o token no painel. Ele fica somente na memória da aba e não é salvo no HTML, URL ou localStorage. Ao fechar/recarregar a aba, será necessário colar novamente.

## Importante
- Não publique o token, não o envie para ninguém e revogue-o em Settings se suspeitar que foi exposto.
- A URL `admin.html` não é uma barreira de segurança. A proteção real para gravação é o token do GitHub.
- No GitHub Free, GitHub Pages exige repositório público. Tornar o repositório privado pode desativar a publicação, dependendo do plano. O site público e o repositório privado são coisas diferentes.
- O arquivo `products.json` fica público porque a loja precisa lê-lo. Nunca coloque tokens ou senhas nele.
- Alterações no JSON são gravadas como commits no repositório. A atualização do Pages pode levar alguns instantes.
