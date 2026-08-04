# Fiora — como colocar no ar (guia pra quem não programa)

Você vai fazer tudo pelo navegador. Sem instalar nada, sem terminal.
São 3 partes. Reserve ~40 minutos na primeira vez.

--------------------------------------------------------------------

## PARTE A — Subir o app (deixa ele online)

1. Crie uma conta no GitHub: https://github.com/signup (é grátis).
2. Já logado, clique no "+" no canto superior direito > "New repository".
   - Repository name: fiora
   - Deixe "Public"
   - Clique "Create repository"
3. Na página que abrir, clique no link "uploading an existing file".
4. Abra a pasta "fiora-deploy" no seu computador, selecione TODOS os
   arquivos e pastas de dentro dela (src, api, package.json, index.html,
   vite.config.js, .gitignore, LEIA-ME.md) e ARRASTE pra dentro da página.
   - NÃO suba a pasta "node_modules" nem "dist" (se existirem).
5. Clique no botão verde "Commit changes".

Agora publique com a Vercel:

6. Crie conta na Vercel: https://vercel.com/signup > escolha
   "Continue with GitHub" (assim já conecta as duas).
7. No painel da Vercel, clique "Add New..." > "Project".
8. Encontre o repositório "fiora" na lista e clique "Import".
9. Não mexa em nada nas configurações. Clique "Deploy".
10. Espere ~1 minuto. Vai aparecer "Congratulations" e um link tipo
    fiora-xxxx.vercel.app — esse é o seu app no ar. Abra e navegue!

Nesse ponto tudo funciona, MENOS o Assistente responder. Falta a Parte B.

--------------------------------------------------------------------

## PARTE B — Ligar o Assistente de IA

O assistente precisa de uma "chave" da IA. Ela é paga por uso (centavos
por resposta), separada da sua assinatura do Claude.

1. Crie conta em https://console.anthropic.com
2. Vá em "Billing" e adicione um crédito inicial (ex.: US$ 5 já dura muito
   pra testes).
3. Vá em "API Keys" > "Create Key". Copie a chave (começa com sk-ant-...).
   Guarde num lugar seguro — ela só aparece uma vez.

Agora coloque a chave na Vercel:

4. No painel da Vercel, abra seu projeto "fiora".
5. Vá em "Settings" > "Environment Variables".
6. Em "Key" escreva exatamente:  ANTHROPIC_API_KEY
   Em "Value" cole a sua chave (sk-ant-...).
7. Clique "Save".
8. Vá na aba "Deployments", ache o deploy do topo, clique nos "..." e
   escolha "Redeploy" (para o app pegar a chave nova).

Pronto: abra seu link .vercel.app, vá no Assistente e pergunte
"Quanto gastei com iFood em julho?". Ele responde de verdade.

--------------------------------------------------------------------

## PARTE C — Ajustes opcionais

- Trocar o "Fiora" por outro nome: procure o texto no app depois.
- Gastar menos com IA: no arquivo api/chat.js troque o modelo
  "claude-sonnet-5" por "claude-haiku-4-5-20251001".
- Domínio próprio (ex.: fiora.com.br): Vercel > Settings > Domains.

## Dúvidas comuns

- "O assistente deu erro": confira se a variável se chama exatamente
  ANTHROPIC_API_KEY e se você fez o Redeploy depois de salvar.
- "As fontes parecem diferentes": no ar elas carregam certo; só não
  aparecem se você abrir o arquivo direto sem internet.
- Lembre-se: os dados são fictícios (demonstração). Conectar bancos de
  verdade é a Fase 3 (agregador de Open Finance).
