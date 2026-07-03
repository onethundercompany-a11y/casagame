# CasaGame

App de gamificação de tarefas domésticas — pronto para publicar na internet.

## Opção mais fácil: Vercel (grátis, sem digitar comando nenhum)

1. Crie uma conta grátis em https://vercel.com (dá pra entrar com GitHub, Google ou e-mail).
2. Suba esta pasta inteira (`casagame-app`) para um repositório no GitHub:
   - Crie um repositório novo em https://github.com/new
   - Envie os arquivos desta pasta para ele (pelo site do GitHub mesmo, arrastando os arquivos, ou usando `git`).
3. No Vercel, clique em **Add New → Project**, selecione o repositório e clique em **Deploy**.
4. O Vercel detecta que é um projeto Vite automaticamente. Em ~1 minuto você recebe um link tipo `casagame.vercel.app`.

Pronto — esse link já é público, funciona no celular e pode ser "instalado" na tela inicial (é um PWA).

## Alternativa: Netlify (também grátis, arrastar e soltar)

1. No seu computador, com [Node.js](https://nodejs.org) instalado, abra um terminal nesta pasta e rode:
   ```
   npm install
   npm run build
   ```
2. Isso cria uma pasta `dist/`.
3. Acesse https://app.netlify.com/drop e arraste a pasta `dist` para lá.
4. Netlify te dá um link público na hora.

## Rodar no seu computador antes de publicar (opcional)

```
npm install
npm run dev
```

Abre em `http://localhost:5173`.

## Importante sobre os dados

Este é um protótipo funcional: os dados (tarefas, pontos, moradores) ficam
salvos apenas na memória do navegador durante o uso — ao recarregar a página,
volta para a casa de demonstração. Para dados que persistem de verdade entre
sessões e dispositivos, o próximo passo é conectar um banco de dados como
Supabase ou Firebase (a estrutura de dados do app já foi pensada para isso).
