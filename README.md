# Rolês de férias com os pequenos

Web app estático (uma página + um arquivo de dados). Sem build, sem servidor, sem banco.

- `index.html`: o app inteiro (HTML, CSS e JS).
- `dados.json`: cópia da base "Ideias de rolês" do Notion. Para atualizar o guia, basta trocar este arquivo.

O app guarda no celular de cada mãe (localStorage) a idade escolhida no "O que fazer?" e a opção "Incluir São Paulo".

## Publicar no Vercel (uma vez)

1. Crie um repositório no GitHub (pode ser privado) e suba estes 3 arquivos:
   ```
   git init && git add . && git commit -m "Primeira versão"
   git branch -M main
   git remote add origin git@github.com:SEU-USUARIO/roles-de-ferias.git
   git push -u origin main
   ```
2. No Vercel: Add New → Project → importe o repositório.
3. Em Framework Preset escolha **Other**. Deixe Build Command e Output Directory vazios. Clique em Deploy.
4. O link fica `https://<nome-do-projeto>.vercel.app`. Dá para trocar o nome em Settings → Domains.

## Atualizar os dados

Peça ao Claude no projeto um `dados.json` novo, troque o arquivo, faça commit e push. O Vercel publica sozinho em cerca de 1 minuto.

## Testar no computador

```
python3 -m http.server 8000
```
e abra http://localhost:8000 (abrir o arquivo direto com duplo clique não carrega os dados).
