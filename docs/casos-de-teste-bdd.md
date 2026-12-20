# Casos de Teste BDD – Autenticação e Produtos
API: https://northwind-test-platform.vercel.app (base `/api/v1`)
Legenda: ✅ automatizado na collection Postman | 📝 especificado (PUT/PATCH, ainda sem request)

## Feature: Autenticação

### POST /auth/login
✅ **Cenário: Login válido**
  Dado que o usuário admin@qatest.com existe
  Quando envia POST /auth/login com e-mail e senha corretos
  Então recebe status 200 e `data.token` não vazio

✅ **Cenário: Senha inválida**
  Dado um usuário existente
  Quando envia senha incorreta
  Então recebe 400/401/403, sem token e com mensagem de erro

✅ **Cenário: Campos vazios**
  Quando envia e-mail e senha vazios
  Então recebe 400/401/422 e sem token

📝 **Cenário: E-mail em formato inválido** → 400/422
📝 **Cenário: Campo password ausente** → 400/422

### POST /auth/register
✅ **Cenário: Cadastro válido**
  Dado um e-mail inédito
  Quando envia full_name, email, password e confirmPassword iguais
  Então recebe 200/201, e-mail retornado e senha não exposta

✅ **Cenário: Senhas diferentes**
  Quando confirmPassword difere de password
  Então recebe 400/422 com mensagem de erro

📝 **Cenário: E-mail já cadastrado** → 409/400
📝 **Cenário: Senha fraca** → 400/422

### GET /auth/me
✅ **Cenário: Token válido** → 200 com e-mail do usuário
✅ **Cenário: Sem token** → 401/403
📝 **Cenário: Token expirado/malformado** → 401

> PUT/PATCH/DELETE não se aplicam à autenticação.

## Feature: Produtos

### POST /products
✅ **Cenário: Cadastro válido**
  Dado um token válido
  Quando envia name, price, stock_quantity, sku, category_id, supplier_id
  Então recebe 201 e os dados retornados refletem o enviado, com `id`

✅ **Cenário: Sem token** → 401/403
✅ **Cenário: Campos inválidos (nome/sku vazios, preço/estoque negativos)** → 400/422
📝 **Cenário: SKU duplicado** → 409/400

### GET /products
✅ **Cenário: Listar com filtros category_id e supplier_id** → 200, lista com id, name, price (price ≥ 0)
📝 **Cenário: Filtro sem resultados** → 200 e lista vazia

### GET /products/{id}
✅ **Cenário: Id existente** → 200, id igual ao solicitado
✅ **Cenário: Id inexistente** → 404 com mensagem
📝 **Cenário: Id não numérico** → 400/404

### PUT /products/{id} (substituição completa)
📝 **Cenário: Atualização completa válida**
  Dado produto existente e token válido
  Quando envia todos os campos (name, price, stock_quantity, sku, category_id, supplier_id)
  Então recebe 200 e os campos refletem o enviado
📝 **Cenário: Campo obrigatório ausente** → 400/422
📝 **Cenário: Sem token** → 401/403
📝 **Cenário: Produto inexistente** → 404

### PATCH /products/{id} (atualização parcial)
📝 **Cenário: Atualizar preço e estoque** → 200, demais campos inalterados
📝 **Cenário: Body vazio** (ao menos um campo é obrigatório) → 400/422
📝 **Cenário: Sem token** → 401/403
📝 **Cenário: Produto inexistente** → 404

## Automação
Cada request tem testes em JavaScript (`pm.test`) nomeados em Dado/Quando/Então. Ordem de execução: Autenticação → Login (salva `token`) e depois Produtos → Cadastro (salva `product_id`) → demais. Rodar no Collection Runner ou via Newman.
