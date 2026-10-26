# Requisitos

Fonte: seção 4 da RFC (`docs/NP2_GoncadasVendas_Leonardo.docx`).

## Requisitos funcionais
| ID | Descrição | Prioridade |
| --- | --- | --- |
| RF01 | Cadastro de usuários com e-mail único e CPF válido | Alta |
| RF02 | Autenticação por e-mail e senha, com senha em hash bcrypt | Alta |
| RF03 | Cadastro, edição e exclusão de produtos pelo administrador | Alta |
| RF04 | Listagem de produtos com filtro por categoria | Alta |
| RF05 | Adicionar e remover itens do carrinho, ligado ao usuário | Alta |
| RF06 | Registrar pedidos com itens, quantidades, tamanhos e total | Alta |
| RF07 | Múltiplos endereços de entrega por usuário | Média |
| RF08 | Adicionar e remover produtos dos favoritos | Média |
| RF09 | Painel administrativo (usuários, produtos e pedidos) | Média |
| RF10 | Editar perfil e trocar senha | Baixa |
| RF11 | Várias imagens por produto | Baixa |

## Requisitos não funcionais
| ID | Categoria | Descrição | Como ficou na versão Next.js |
| --- | --- | --- | --- |
| RNF01 | Desempenho | Leitura em menos de 300 ms | `/api/health` mede o banco com limite de 3 s; metas medidas no Application Insights |
| RNF02 | Segurança | Senha com hash; proteção contra SQL Injection | bcrypt (custo 10) e Prisma (consultas parametrizadas); resposta de tempo igual para e-mail inexistente |
| RNF03 | Usabilidade | Interface responsiva | Tailwind 4, mobile first |
| RNF04 | Disponibilidade | 99% em produção | Azure Container Apps + health check |
| RNF05 | Portabilidade | Rodar sem dependências obrigatórias | Imagem Docker única (`output: "standalone"`) |
| RNF06 | Manutenibilidade | Separação de responsabilidades | Camadas `app → services → repositories` e testes automatizados |

## Regras de negócio
- **RN01** Carrinho, favoritos e pedido só para usuário autenticado.
- **RN02** O carrinho fica no banco, ligado ao usuário, e é mantido entre sessões.
- **RN03** Produto só aparece no catálogo com preço maior que zero.
- **RN04** Excluir usuário **não** apaga os pedidos (o usuário recebe `deletedAt`, soft delete).
- **RN05** Só quem tem role `ADMIN` acessa `/admin`.
- **RN06** CPF e e-mail são únicos.
- O preço do item é congelado na hora do pedido (`OrderItem.unitPrice`).

## Fora do escopo (v1.0)
Pagamento (PIX/cartão), app nativo, integração com ERP, notificações, API REST pública,
IA, avaliações, cupons e multi-vendedor.
