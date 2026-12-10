# Entregável 6 – Semana 13
## Consumo de API Pública

Projeto simples feito com React, Vite, React Router e Tailwind CSS. A aplicação consulta endereços usando a API pública ViaCEP.

### O que foi feito

- Formulário para digitar um CEP.
- Consulta à API ViaCEP usando `fetch` e `async/await`.
- Consulta inicial feita dentro de `useEffect`.
- Consulta do formulário feita no envio do formulário.
- Estado de carregamento enquanto a API responde.
- Mensagem de erro para falhas na consulta ou CEP inválido.
- Exibição dos dados em um card.
- Rota `/nao-encontrado` com botão para voltar à página inicial.

### Como executar

1. Instale o Node.js.
2. Abra esta pasta no VS Code.
3. Abra o terminal dentro da pasta.
4. Execute `npm install`.
5. Execute `npm run dev`.
6. Abra no navegador o endereço mostrado no terminal.

### Reflexão

**Por que o useEffect é o local ideal para chamadas de API?**

O `useEffect` pode executar uma ação depois que o componente aparece na tela. Por isso, ele é útil para carregar dados iniciais de uma API quando a página abre. Quando a busca depende de um botão ou formulário, a chamada pode ficar diretamente no evento de envio.

**Como try/catch e response.ok ajudam a lidar com erros de rede e erros HTTP?**

O `try/catch` permite tratar problemas que acontecem durante a requisição, como falhas de conexão. Já `response.ok` verifica se a resposta HTTP foi bem-sucedida. Assim, podemos mostrar uma mensagem em vez de deixar a aplicação quebrar.

### API utilizada

ViaCEP: https://viacep.com.br/
