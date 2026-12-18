# Simulador de Receitas para Infoprodutores

Quanto um curso pode faturar se 5% das pessoas interessadas se matricularem? O simulador permite testar preços e taxas de conversão, comparar projeções mensais e anuais e exportar os resultados em PDF.

[**Acessar o simulador**](https://simuladordereceitasgabriel.vercel.app) · [Executar localmente](#executar-localmente) · [Consultar a API](#api)

> [!WARNING]
> Este projeto é uma demonstração. Use dados fictícios e uma senha exclusiva para testes. A versão atual armazena senhas em texto simples e usa o identificador enviado pelo navegador para consultar e criar cursos. Antes de receber dados reais, implemente hash de senhas e valide a sessão e a propriedade dos cursos no servidor.

## Exemplo de simulação

Para um público de 1.000 pessoas, com conversão de 5% e preço mensal de R$ 99,00 por aluno, o simulador calcula os seguintes valores.

| Indicador | Cálculo | Resultado |
| --- | --- | ---: |
| Alunos estimados | 1.000 × 5% | 50 |
| Receita mensal | 50 × R$ 99,00 | R$ 4.950,00 |
| Receita anual | R$ 4.950,00 × 12 | R$ 59.400,00 |

A projeção anual mantém a receita mensal constante e não desconta custos, impostos ou taxas de plataforma. A taxa de cancelamento (*churn*) afeta apenas o indicador de valor por aluno (LTV), que usa uma fórmula simplificada.

## Como usar

1. Crie uma conta de teste e faça login.
2. Clique em **+** para cadastrar um curso. Informe o título, preencha os detalhes e, se quiser, adicione uma capa de até 4 MB.
3. Clique em **?** no cartão do curso para abrir o simulador.
4. Informe o público, o preço, a conversão e a taxa de cancelamento. Execute a simulação e gere o PDF.
5. Altere o preço ou a conversão e simule novamente para comparar os cenários.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Interface | React, TypeScript, Tailwind CSS e React Router |
| Desenvolvimento e build | Vite e npm |
| API | Vercel Functions com Node.js |
| Banco de dados | PostgreSQL no Neon |
| Capas dos cursos | Vercel Blob |
| Relatórios | jsPDF |

## Executar localmente

Use Node.js 26, npm e uma conta no Neon. Para executar a API localmente, use a CLI da Vercel.

### 1. Instale as dependências

```bash
git clone https://github.com/GabrielPlagensS/Simulador_de_receitas.git
cd Simulador_de_receitas/simulador
npm ci
```

Execute os próximos comandos dentro de `simulador/`, onde ficam o aplicativo e a API.

### 2. Prepare o banco de desenvolvimento

Crie um banco ou uma branch de desenvolvimento no Neon. No editor SQL, execute [db/schema.sql](simulador/db/schema.sql) para criar as tabelas `User` e `Course`. Cada curso pertence a um usuário pela chave estrangeira `Course.userId`.

O script cria tabelas ausentes. Ele não corrige automaticamente a estrutura de tabelas existentes.

### 3. Configure as variáveis de ambiente

Copie [.env.example](simulador/.env.example) para `.env.local` dentro de `simulador/`. No PowerShell, use o comando abaixo.

```powershell
Copy-Item .env.example .env.local
```

| Variável | Quando é necessária | Valor esperado |
| --- | --- | --- |
| `DATABASE_URL` | Cadastro, login e cursos | URL de conexão PostgreSQL do Neon |
| `BLOB_READ_WRITE_TOKEN` | Envio de capas | Token de um armazenamento público do Vercel Blob |

Mantenha as credenciais no servidor. Não use o prefixo `VITE_` nessas variáveis nem envie o arquivo `.env.local` ao GitHub. As capas enviadas ficam acessíveis por URL pública.

### 4. Inicie a aplicação

```bash
npx vercel dev
```

Na primeira execução, siga as instruções da CLI para entrar na conta e selecionar o projeto de desenvolvimento. Abra o endereço exibido no terminal.

| Comando | Finalidade |
| --- | --- |
| `npx vercel dev` | Executar a interface e as funções da API |
| `npm run dev` | Executar somente a interface com Vite |
| `npm run build` | Verificar os tipos e gerar a interface em `dist/` |
| `npm run preview` | Visualizar o build da interface |
| `npm run lint` | Analisar o código com ESLint |

## API

| Método | Rota | Função |
| --- | --- | --- |
| POST | [`/api/register`](simulador/api/register.ts) | Cadastrar um usuário |
| POST | [`/api/login`](simulador/api/login.ts) | Verificar e-mail e senha |
| POST | [`/api/course`](simulador/api/course.ts) | Criar um curso com capa opcional |
| GET | [`/api/courses?userId=...`](simulador/api/courses.ts) | Listar os cursos de um usuário |

O cadastro e o login recebem JSON. A criação de cursos usa `multipart/form-data`, exige `userId` e `title` e aceita os campos `hours`, `lessons`, `level`, `createdAt`, `profissao`, `image`, `description`, `price` e `language`. Envie a data no formato `AAAA-MM-DD`.

## Publicação na Vercel

Ao importar o repositório, selecione **Vite** e defina **Root Directory** como `simulador`. Use `npm run build` para o build e `dist` como diretório de saída. Configure as variáveis por ambiente e faça um novo deploy após alterá-las.

Se o cadastro falhar apenas ao anexar uma capa, confira o limite de 4 MB, o acesso público do Blob e a presença de `BLOB_READ_WRITE_TOKEN` no ambiente publicado. Se a listagem também falhar, confira a conexão do Neon e as tabelas do banco.

## Autor

[Gabriel Plagens Schuinsekel](https://github.com/GabrielPlagensS)
