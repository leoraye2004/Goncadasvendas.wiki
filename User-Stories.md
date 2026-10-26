# User Stories

Personas da RFC: **João** (vendedor autônomo, usa só o celular) e **Maria** (lojista que quer organizar
produtos e acompanhar pedidos). Abaixo, "cliente" é quem compra e "administrador" é quem gerencia a loja.

| UC | História | Regras / aceite resumido |
| --- | --- | --- |
| UC01 | Como **visitante**, quero me cadastrar com nome, e-mail, CPF, data de nascimento e senha, para ter uma conta. | E-mail e CPF únicos (RN06); CPF válido; senha de 8 a 72 caracteres |
| UC02 | Como **usuário**, quero entrar com e-mail e senha, para acessar minha conta. | Mensagem de erro igual para e-mail inexistente e senha errada; usuário excluído não entra |
| UC03 | Como **administrador**, quero cadastrar, editar e excluir produtos com imagem, para manter o catálogo atualizado. | Só ADMIN (RN05); imagem no Azure Blob; várias imagens (RF11) |
| UC04 | Como **cliente**, quero navegar pelo catálogo e filtrar por categoria, para achar o que procuro. | Só produtos com preço > 0 (RN03) |
| UC05 | Como **cliente**, quero adicionar, remover e ajustar a quantidade de itens no carrinho, para montar meu pedido. | Só logado (RN01); carrinho salvo no banco (RN02); único por produto + tamanho |
| UC06 | Como **cliente**, quero escolher um endereço e finalizar o pedido, para comprar. | Preço congelado em `OrderItem.unitPrice`; endereço salvo como cópia no pedido |
| UC07 | Como **cliente**, quero favoritar produtos, para encontrá-los depois. | Só logado (RN01); um favorito por produto |
| UC08 | Como **cliente**, quero cadastrar, editar e excluir endereços de entrega, para receber meus pedidos. | CEP, rua, número, bairro, cidade e estado |
| UC09 | Como **administrador**, quero ver, editar e excluir usuários, para controlar quem usa o sistema. | Excluir é soft delete e não apaga pedidos (RN04) |
| UC10 | Como **administrador**, quero ver os pedidos de todos os clientes, para acompanhar as vendas. | Lista e detalhe; só ADMIN (RN05) |

## Extras da RFC
- **RF10** Como usuário, quero editar meu perfil e trocar a senha, para manter meus dados corretos.

## Fluxos de ponta a ponta (testados)
1. **Cadastro → login → perfil:** UC01, UC02, RF10.
2. **Catálogo → carrinho → endereço → pedido:** UC04, UC05, UC08, UC06.
3. **Administração:** UC03 (produto com imagem), UC10 (pedidos), UC09 (usuários).
