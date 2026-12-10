# Cardápio digital (Full Stack Week)

Cardápio digital de restaurante, feito durante a Full Stack Week. O cliente abre a página do restaurante, escolhe se vai comer no local ou levar e vê o cardápio separado por categoria.

## O que já funciona

- **Página do restaurante** (`/[slug]`): logo, boas-vindas e a escolha entre "Para comer aqui" e "Para levar".
- **Cardápio** (`/[slug]/menu`): cabeçalho do restaurante, categorias e os produtos de cada uma, com foto, descrição e preço.
- **Banco de dados** modelado com Prisma: restaurante, categorias, produtos e pedidos.
- **Dados de exemplo**: o script de seed cria o restaurante "FSW Donalds" com 23 produtos.

Ainda não tem carrinho nem fechamento de pedido. As tabelas de pedido já existem no banco, mas as telas não.

## Tecnologias

- [Next.js 15](https://nextjs.org) (App Router) e React 19
- TypeScript
- [Prisma](https://www.prisma.io) com PostgreSQL
- Tailwind CSS e componentes do [shadcn/ui](https://ui.shadcn.com)

## Como rodar

Você precisa do Node.js 18 ou mais novo e de um banco PostgreSQL.

1. Clone o repositório e instale as dependências:

   ```bash
   git clone https://github.com/luisplacco/projeto-fullstackweek.git
   cd projeto-fullstackweek
   npm install
   ```

2. Crie um arquivo `.env` na raiz com o endereço do seu banco:

   ```
   DATABASE_URL="postgresql://usuario:senha@localhost:5432/cardapio"
   ```

3. Crie as tabelas e carregue os dados de exemplo:

   ```bash
   npx prisma migrate dev
   npx prisma db seed
   ```

4. Suba o servidor:

   ```bash
   npm run dev
   ```

5. Abra <http://localhost:3000/fsw-donalds>.

## Estrutura

```
prisma/              modelo do banco, migrações e seed
src/app/[slug]/      página do restaurante e do cardápio
src/components/ui/   componentes de interface (shadcn/ui)
src/data/            consultas ao banco
src/lib/             conexão do Prisma e utilitários
```
