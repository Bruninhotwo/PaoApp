# Diário do Pão

App de controle para motorista de aplicativo: turnos com cronômetro, ganhos e gastos, km rodados, balanço diário com valor da hora, painel do mês e aba do carro (IPVA, seguro e manutenções).

É um único arquivo, `index.html`, sem build e sem dependências.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo `diario-do-pao`).
2. Envie `index.html` e este `README.md` para a raiz do repositório.
3. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em um ou dois minutos o app fica em `https://SEU-USUARIO.github.io/diario-do-pao/`.
5. No celular, abra o link e use **Compartilhar → Adicionar à Tela de Início** para ter um ícone de app.

## Onde ficam os dados

Os dados ficam no `localStorage` do navegador do aparelho (chave `diario-motorista-v1`).

- Limpar os dados do navegador apaga tudo. Use **Ajustes → Copiar backup** de vez em quando e guarde o texto.
- Para levar os dados a outro aparelho, copie o backup num e use **Restaurar** no outro.
- A sincronização com a conta ("salvo na conta") só funciona dentro do Claude. Fora dele o app usa só o aparelho.

## Atualizar o app

Depois de trocar o `index.html` no GitHub, abra o app e toque no botão de atualizar (canto do cabeçalho ou **Ajustes → Atualizar agora**). Ele salva os dados e recarrega a página. Como a chave de armazenamento é a mesma, nada se perde.

Se o celular guardar a versão antiga em cache, feche e abra o app de novo.

## Detalhes

- O dia de trabalho vira às 5h da manhã: turnos da madrugada contam no dia anterior.
- Valores monetários em reais (pt-BR). Funciona em modo claro e escuro.
