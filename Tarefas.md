# Detalhamento das Tarefas do Processo de Compra

### Nome da Tarefa: Pesquisar pela informação do jogo que deseja encontrar
- **Dados de entrada**: Nome do jogo, empresa desenvolvedora ou outros critérios de busca.
- **Detalhamento do passo a passo da tarefa**:
  - O cliente insere os critérios de busca na plataforma.
  - O sistema consulta a base de dados e retorna os jogos que correspondem aos critérios informados.
- **Dados de saída**: Lista de jogos disponíveis com base na pesquisa.

### Nome da Tarefa: Exibir a disponibilidade dos jogos
- **Dados de entrada**: Lista de jogos encontrados na pesquisa.
- **Detalhamento do passo a passo da tarefa**:
  - O sistema exibe as opções de jogos que correspondem à busca, mostrando detalhes como preço, disponibilidade e especificações.
- **Dados de saída**: Cliente escolhe um jogo.

### Nome da Tarefa: Adicionar jogo ao carrinho
- **Dados de entrada**: Jogo escolhido pelo cliente.
- **Detalhamento do passo a passo da tarefa**:
  - O cliente seleciona um dos jogos exibidos e adiciona ao carrinho.
  - O sistema armazena essa escolha e direciona para o próximo passo.
- **Dados de saída**: Carrinho atualizado com o jogo selecionado.

### Nome da Tarefa: Solicitar dados de Cadastro/Login
- **Dados de entrada**: Dados cadastrais do cliente (nome, e-mail, senha, etc.).
- **Detalhamento do passo a passo da tarefa**:
  - O sistema verifica se o cliente já possui conta. 
  - Se sim, solicita login.
  - Se não, direciona para o cadastro.
- **Dados de saída**: Cliente autenticado e pronto para finalizar a compra.

### Nome da Tarefa: Disponibilizar opção de se cadastrar
- **Dados de entrada**: Dados cadastrais do cliente (nome, e-mail, senha, etc.).
- **Detalhamento do passo a passo da tarefa**:
  - O cliente pode criar sua conta em nossa plataforma.
- **Dados de saída**: Cliente cadastrado.

### Nome da Tarefa: Escolher forma de pagamento
- **Dados de entrada**: Informações cadastrais do cliente e jogo no carrinho.
- **Detalhamento do passo a passo da tarefa**:
  - O cliente seleciona uma das opções de pagamento disponíveis (cartão, PIX, boleto).
  - O sistema valida a escolha e direciona para a API do banco parceiro.
- **Dados de saída**: Cliente encaminhado para a finalização do pagamento.

---

# Detalhamento das Tarefas do Processo de Pagamento

### Nome da Tarefa: Escolher a forma de pagamento
- **Dados de entrada**: Cadastro do cliente confirmado.
- **Detalhamento do passo a passo da tarefa**:
  - O sistema exibe as opções de pagamento disponíveis (cartão de crédito/débito, Pix, boleto).
  - O cliente escolhe a opção desejada.
  - O sistema armazena a escolha e direciona para o próximo passo.
- **Dados de saída**: Forma de pagamento selecionada.

### Nome da Tarefa: Direcionar para a API do banco
- **Dados de entrada**: Forma de pagamento escolhida pelo cliente.
- **Detalhamento do passo a passo da tarefa**:
  - O sistema direciona o cliente para a API do banco correspondente à forma de pagamento escolhida.
  - O cliente é solicitado a preencher as informações necessárias para o pagamento.
- **Dados de saída**: Solicitação dos dados do comprador na API do banco.

### Nome da Tarefa: Solicitar dados do comprador
- **Dados de entrada**: API do banco solicitando informações do cliente.
- **Detalhamento do passo a passo da tarefa**:
  - A API do banco solicita os dados necessários para processar o pagamento (exemplo: número do cartão, CPF, código de segurança).
  - O cliente preenche as informações.
- **Dados de saída**: Dados do comprador fornecidos.

### Nome da Tarefa: Fornecer os dados para pagamento
- **Dados de entrada**: Informações do cliente preenchidas na API do banco.
- **Detalhamento do passo a passo da tarefa**:
  - O cliente revisa e confirma os dados preenchidos.
  - O sistema encaminha os dados para processamento do pagamento.
- **Dados de saída**: Pagamento enviado para processamento.

### Nome da Tarefa: Processar pagamento
- **Dados de entrada**: Informações de pagamento enviadas para o banco.
- **Detalhamento do passo a passo da tarefa**:
  - A API do banco processa a transação.
  - O sistema aguarda a resposta do banco (aprovação ou recusa).
- **Dados de saída**: Confirmação ou erro no pagamento.

### Nome da Tarefa: Aprovar compra
- **Dados de entrada**: Confirmação do pagamento pelo banco.
- **Detalhamento do passo a passo da tarefa**:
  - O banco confirma a aprovação da compra.
  - O sistema registra a transação como concluída.
  - O cliente recebe a notificação da aprovação da compra.
- **Dados de saída**: Jogo liberado para o cliente.

### Nome da Tarefa: Direcionar para a biblioteca de compras
- **Dados de entrada**: Compra aprovada e jogo liberado.
- **Detalhamento do passo a passo da tarefa**:
  - O cliente é redirecionado para sua biblioteca de compras.
  - O jogo comprado aparece disponível para download.
- **Dados de saída**: Jogo disponível para o cliente.

---

# Detalhamento das Tarefas do Processo de Download

### Nome da Tarefa: Acessar biblioteca de compras
- **Dados de entrada**: Conta do cliente autenticada.
- **Detalhamento do passo a passo da tarefa**:
  - O cliente acessa a aba "Biblioteca de Compras".
  - O sistema exibe todos os jogos adquiridos anteriormente.
- **Dados de saída**: Lista de jogos disponíveis para download.

### Nome da Tarefa: Escolher jogo para download
- **Dados de entrada**: Biblioteca de jogos do cliente.
- **Detalhamento do passo a passo da tarefa**:
  - O cliente seleciona um dos jogos disponíveis em sua biblioteca.
  - O sistema prepara o jogo para download.
- **Dados de saída**: Jogo pronto para escolha do local de armazenamento.

### Nome da Tarefa: Selecionar local de armazenamento do jogo
- **Dados de entrada**: Jogo pronto para download.
- **Detalhamento do passo a passo da tarefa**:
  - O sistema solicita que o cliente escolha uma pasta onde deseja salvar o jogo.
  - O cliente define a pasta de destino.
- **Dados de saída**: Local de armazenamento definido.

### Nome da Tarefa: Realizar o download do jogo
- **Dados de entrada**: Confirmação do local de armazenamento.
- **Detalhamento do passo a passo da tarefa**:
  - O sistema solicita a confirmação do cliente para iniciar o download.
  - O download do jogo começa e seu progresso pode ser acompanhado.
  - Ao final, o sistema verifica a integridade do arquivo.
- **Dados de saída**: Jogo baixado na pasta escolhida.

### Nome da Tarefa: Criar atalho na área de trabalho (opcional)
- **Dados de entrada**: Jogo baixado e instalado.
- **Detalhamento do passo a passo da tarefa**:
  - O sistema oferece a opção de criar um atalho na área de trabalho.
  - O cliente escolhe se deseja criar ou não.
  - Caso aceite, o atalho é gerado automaticamente.
- **Dados de saída**: Acesso ao jogo na pasta de instalação e/ou atalho criado.

### Nome da Tarefa: Acessar os jogos
- **Dados de entrada**: Jogo instalado e disponível no sistema.
- **Detalhamento do passo a passo da tarefa**:
  - O cliente pode abrir o jogo através da pasta escolhida ou pelo atalho na área de trabalho.
  - O sistema inicia a execução do jogo.
- **Dados de saída**: Jogo em execução.

### Nome da Tarefa: Jogar e utilizar as funcionalidades
- **Dados de entrada**: Jogo iniciado.
- **Detalhamento do passo a passo da tarefa**:
  - O cliente interage com o jogo conforme desejar.
  - Todas as funcionalidades do jogo ficam disponíveis para uso.
- **Dados de saída**: Processo concluído com sucesso.
