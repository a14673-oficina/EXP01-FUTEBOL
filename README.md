# Futebol App

## Sobre o Projeto

Este projeto é uma aplicação web simples desenvolvida para a gestão de clubes e jogadores de futebol. A aplicação permite aos utilizadores realizar operações CRUD (Criar, Ler, Atualizar, Apagar) em registos de jogadores e visualizar informações sobre clubes. A interface é construída com HTML, CSS e JavaScript, e utiliza o Supabase como backend para a persistência e gestão de dados.

## Funcionalidades

*   **Gestão de Jogadores:** Adicionar, editar e apagar jogadores da base de dados.
*   **Visualização de Dados:** Exibir listas detalhadas de clubes e jogadores.
*   **Filtragem:** Filtrar jogadores por país ou por clube para facilitar a pesquisa.
*   **Interface Responsiva:** Layout adaptável para diferentes tamanhos de ecrã.
*   **Integração Supabase:** Conexão direta com o Supabase para todas as operações de dados.

## Tecnologias Utilizadas

*   **Frontend:**
    *   HTML5
    *   CSS3
    *   JavaScript
*   **Backend/Base de Dados:**
    *   Supabase (para base de dados e API)
*   **Bibliotecas:**
    *   Supabase JavaScript Client Library

## Estrutura do Projeto

```
M7-futebol/
├── futebol-supebase.txt
├── index.html
├── script.js
└── style.css
```

*   `index.html`: O ficheiro principal que contém a estrutura HTML da aplicação, incluindo formulários para adicionar e filtrar, bem como as secções para exibir clubes e jogadores.
*   `script.js`: Contém toda a lógica JavaScript da aplicação, incluindo a interação com o Supabase, manipulação do DOM para exibir dados e gerir eventos de utilizador (adicionar, editar, apagar, filtrar).
*   `style.css`: Define os estilos visuais da aplicação, garantindo uma apresentação limpa e responsiva.
*   `futebol-supebase.txt`: Contém as credenciais do Supabase e o esquema SQL para a criação das tabelas `clube` e `jogador`, juntamente com dados de exemplo.

## Configuração e Uso

### Pré-requisitos

Não são necessários pré-requisitos complexos, uma vez que o projeto utiliza um cliente Supabase já configurado e é executado diretamente no navegador.

### Instalação

1.  **Descarregar o Projeto:** Faça o download do ficheiro `M7-futebol.zip` e extraia o seu conteúdo para uma pasta local.
2.  **Configuração do Supabase (Opcional):** O projeto já está configurado para usar uma instância Supabase específica. Se desejar usar a sua própria instância Supabase, precisará de:
    *   Criar um projeto no Supabase.
    *   Criar as tabelas `clube` e `jogador` usando o esquema fornecido em `futebol-supebase.txt`.
    *   Inserir os dados de exemplo (também em `futebol-supebase.txt`).
    *   Atualizar `SUPABASE_URL` e `SUPABASE_KEY` no ficheiro `script.js` com as suas próprias credenciais.

### Como Executar

1.  Abra o ficheiro `index.html` no seu navegador web preferido.
2.  A aplicação será carregada e os dados dos clubes e jogadores serão exibidos automaticamente (se a conexão com o Supabase for bem-sucedida).

### Interação com a Aplicação

*   **Adicionar Jogador:** Preencha os campos na secção "Adicionar Jogador" e clique no botão correspondente.
*   **Filtrar Jogadores:** Utilize os campos de filtro por país ou clube e clique nos botões para aplicar os filtros. O botão "Mostrar todos" remove os filtros.
*   **Editar Jogador:** Clique no botão "Editar" ao lado de um jogador para abrir um modal, onde poderá atualizar as suas informações. Clique em "Guardar" para aplicar as alterações.
*   **Apagar Jogador:** Clique no botão "Apagar" ao lado de um jogador para removê-lo da base de dados.

## Esquema da Base de Dados

O projeto utiliza as seguintes tabelas no Supabase:

### Tabela `clube`

| Coluna      | Tipo      | Descrição                               |
| :---------- | :-------- | :-------------------------------------- |
| `nomeclube` | `VARCHAR` | Nome do clube (Chave Primária)          |
| `pais`      | `VARCHAR` | País de origem do clube                 |
| `idade`     | `INTEGER` | Idade do clube (anos)                   |
| `estadio`   | `VARCHAR` | Nome do estádio do clube                |

### Tabela `jogador`

| Coluna        | Tipo      | Descrição                                       |
| :------------ | :-------- | :---------------------------------------------- |
| `numatleta`   | `BIGINT`  | Número de atleta (Chave Primária, auto-gerado) |
| `nomejogador` | `VARCHAR` | Nome completo do jogador (Não Nulo)             |
| `pais`        | `VARCHAR` | País de origem do jogador                       |
| `idade`       | `INTEGER` | Idade do jogador                                |
| `posicao`     | `VARCHAR` | Posição em campo do jogador                     |
| `nomeclube`   | `VARCHAR` | Clube ao qual o jogador pertence (Chave Estrangeira para `clube.nomeclube`) |

## Melhorias Futuras

*   **Autenticação e Autorização:** Implementar um sistema de autenticação de utilizadores para proteger as operações de escrita e garantir que apenas utilizadores autorizados possam modificar os dados.
*   **Validação de Formulários:** Adicionar validação robusta nos formulários para melhorar a integridade dos dados e a experiência do utilizador.
*   **Interface de Utilizador (UI/UX):** Aprimorar o design visual e a usabilidade da aplicação, incluindo feedback mais claro para as ações do utilizador e um layout mais moderno.
*   **Paginação e Pesquisa Avançada:** Para conjuntos de dados maiores, implementar paginação e opções de pesquisa mais sofisticadas para otimizar a navegação e o desempenho.
*   **Tratamento de Erros:** Desenvolver um sistema de tratamento de erros mais abrangente e amigável, com mensagens claras para o utilizador.
*   **Otimização de Performance:** Investigar e aplicar otimizações para as chamadas à API do Supabase e a renderização da interface, especialmente em cenários com muitos dados.

---

*Documentação gerada por Manus AI.*
