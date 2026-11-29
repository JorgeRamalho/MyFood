# MyFood

Plataforma de delivery para pedir comida em restaurantes da região, do cardápio até o acompanhamento do pedido.

📂 **Repositório:** [github.com/JorgeRamalho/MyFood](https://github.com/JorgeRamalho/MyFood)

## Sobre

O MyFood é um site de pedidos para quem quer escolher um restaurante, montar a sacola e acompanhar a entrega. O catálogo de demonstração cobre restaurantes de Guaíra e arredores, em Curitiba. O site conversa com a API quando ela está no ar e, fora isso, usa os dados locais do próprio front-end. Também dá para instalar o site como aplicativo (PWA).

## Funcionalidades

- Página inicial com categorias, restaurantes em destaque e um carrossel de pratos
- Busca de restaurantes por nome, culinária ou categoria
- Cardápio do restaurante, com preço e inclusão do prato na sacola
- Sacola com quantidade, taxa de entrega, endereço de demonstração e forma de pagamento na entrega
- Fechamento do pedido na API e lista de pedidos com status (preparando, a caminho, entregue ou cancelado)
- Cadastro, login e sessão de convidado
- Painel para conta de restaurante ou administrador atualizar o status dos pedidos
- Instalação do site no celular ou no computador, com QR Code na página de download

## Tecnologias

- HTML, CSS e JavaScript com React
- Vite e React Router
- Node.js, TypeScript e NestJS
- PostgreSQL e Prisma
- Autenticação com JWT
- PWA com Vite

## Como executar

O site sobe com o script `dev` da raiz, depois de instalar as dependências do front-end. A porta é a do Vite.

```bash
git clone https://github.com/JorgeRamalho/MyFood.git
cd MyFood
npm --prefix frontend install
npm run dev
```

O site abre em `http://localhost:5173`. Com a API desligada, a busca e o cardápio usam os dados locais de demonstração.

Para a API, com Docker instalado:

```bash
npm --prefix backend install
cp backend/.env.example backend/.env
npm run db:setup
npm run dev:backend
```

A API abre em `http://localhost:3333/api`. O Postgres do `docker-compose.yml` fica na porta 5434. O comando `npm run dev:stack` sobe o site e a API juntos.

## Estrutura do projeto

A documentação extra está em [`docs/`](docs/README.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `frontend/` | Site canônico em React e Vite |
| `backend/` | API NestJS, autenticação, cardápio e pedidos |
| `docs/` | Arquitetura, API, marca e planejamento |
| `docker-compose.yml` | Postgres 16 para a API |
| `index.html` | Atalho da raiz para o site em `frontend/` |
| `frontend/archive/next/` | Versão antiga em Next.js, fora do fluxo atual |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
