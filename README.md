# Plano de Desenvolvimento da API - Sistema de Receitas Culinárias

## Visão Geral do Projeto

API RESTful para plataforma de receitas culinárias com funcionalidades de gerenciamento de chefs, receitas, usuários e interações sociais.

---

### Sprint 1 - Módulo Chef

# Momentos para Git Commit

1. **Setup inicial:** Configuração do projeto, dependências e estrutura de pastas
    
    ```bash
    git commit -m "feat: setup inicial do projeto com estrutura base"
    ```
    
2. **Modelo e migração:** Criação do modelo Chef e migração do banco
    
    ```bash
    git commit -m "feat: criar modelo Chef e migração do banco de dados"
    ```
    
3. **Controller básico:** Implementação do controller com CRUD básico
    
    ```bash
    git commit -m "feat: implementar CRUD básico para chefs"
    ```
    
4. **Rotas e validações:** Definição das rotas e validações de entrada
    
    ```bash
    git commit -m "feat: adicionar rotas e validações para módulo de chefs"
    ```

---

### Sprint 2 - Módulo Receitas

# Momentos para Git Commit

1. **Modelo e relacionamentos:** Criação do modelo Recipe e relacionamentos
    
    `git commit -m "feat: criar modelo Recipe com relacionamento Many-to-Many com Chef"`
    
2. **Controller e rotas:** Implementação do controller e rotas
    
    `git commit -m "feat: implementar CRUD completo para receitas"`
    
3. **Filtros e busca:** Implementação de filtros e sistema de busca
    
    `git commit -m "feat: adicionar filtros e busca avançada para receitas"`
    
4. **Validações específicas:** Tempo de preparo, porções, etc.
    
    `git commit -m "feat: adicionar validações específicas para receitas"`
    
5. **Testes de integração:** Testes com relacionamentos
    
    `git commit -m "test: adicionar testes de integração receitas-chefs"`
    
---

### Sprint 3 - Upload de Imagens

# Momentos para Git Commit

1. **Configuração de upload:** Middleware e configuração do multer
    
    `git commit -m "feat: configurar middleware para upload de arquivos"`
    
2. **Endpoint de upload:** Implementar rota de upload de imagem
    
    `git commit -m "feat: implementar upload de imagem para receitas"`
    
3. **Validações e tratamento:** Validação de tipos e tratamento de erros
    
    `git commit -m "feat: adicionar validações e tratamento de erro para uploads"`
    
4. **Servir arquivos estáticos:** Configuração para servir imagens
    
    `git commit -m "feat: configurar servidor para arquivos estáticos"`
    
---

### Sprint 4 - Módulo Usuário

# Momentos para Git Commit

1. **Modelo de usuário:** Criação do modelo e migração
    
    `git commit -m "feat: criar modelo User com validações e hash de senha"`
    
2. **Sistema de registro:** Implementar endpoint de registro
    
    `git commit -m "feat: implementar sistema de registro de usuários"`
    
3. **Perfil de usuário:** Endpoints de perfil e atualização
    
    `git commit -m "feat: implementar gestão de perfil de usuário"`
    
4. **Validações e segurança:** Validações de email e segurança
    
    `git commit -m "feat: adicionar validações de segurança para usuários"`
    
---

### Sprint 5 - Autenticação JWT

# Momentos para Git Commit

1. **Configuração JWT:** Setup de JWT e variáveis de ambiente
    
    `git commit -m "feat: configurar JWT e variáveis de ambiente"`
    
2. **Sistema de login:** Implementar endpoint de login
    
    `git commit -m "feat: implementar sistema de login com JWT"`
    
3. **Middleware de auth:** Middleware para proteger rotas
    
    `git commit -m "feat: implementar middleware de autenticação"`
    
4. **Logout e refresh:** Sistemas de logout e refresh token
    
    `git commit -m "feat: implementar logout e refresh token"`
    
5. **Proteção de rotas:** Aplicar autenticação nas rotas necessárias
    
    `git commit -m "feat: aplicar autenticação nas rotas protegidas"`
    
---

### Sprint 6 - Módulo Favoritas

# Momentos para Git Commit

1. **Modelo de favoritas:** Criação do modelo e relacionamentos
    
    `git commit -m "feat: criar modelo Favorita com relacionamentos"`
    
2. **Sistema de favoritas:** Implementar lógica de favoritar
    
    `git commit -m "feat: implementar sistema de receitas favoritas"`
    
3. **Sistema de remoção:** Implementar lógica de remoção
    
    `git commit -m "feat: implementar remoção de receitas favoritas"`
    
4. **Controle de duplicação:** Evitar receitas duplicadas
    
    `git commit -m "feat: implementar controle de receitas únicas favoritas"`
    
5. **Estatísticas:** Contadores e relatórios
    
    `git commit -m "feat: implementar estatísticas de receitas favoritas"`
    
---

### Sprint 7 - Sistema de Curtidas

# Momentos para Git Commit

1. **Modelo de curtidas:** Criação do modelo e relacionamentos
    
    `git commit -m "feat: criar modelo Curtida com relacionamentos únicos"`
    
2. **Sistema de curtidas:** Implementar curtir/descurtir
    
    `git commit -m "feat: implementar sistema de curtidas para receitas"`
    
3. **Funcionalidades extras:** Rankings e listas
    
    `git commit -m "feat: adicionar rankings e listagens de receitas curtidas"`

---

### Sprint 8 - Sistema de Comentários

# Momentos para Git Commit

1. **Modelo de comentários:** Criação do modelo
    
    `git commit -m "feat: criar modelo Comentario com sistema de avaliação"`
    
2. **CRUD de comentários:** Operações básicas
    
    `git commit -m "feat: implementar CRUD completo para comentários"`
    
3. **Sistema de avaliação:** Média de avaliações por receita
    
    `git commit -m "feat: implementar sistema de avaliação por estrelas"`
    
4. **Permissões e moderação:** Controle de acesso e moderação
    
    `git commit -m "feat: adicionar permissões e sistema de moderação"`
    
---

## Commits Gerais Recomendados

### Durante o Desenvolvimento

- **Refatoração:** `git commit -m "refactor: melhorar estrutura do código"`
- **Correções:** `git commit -m "fix: corrigir bug na validação de email"`
- **Documentação:** `git commit -m "docs: adicionar documentação da API"`
- **Configuração:** `git commit -m "config: configurar ambiente de produção"`

### Ao Final de Cada Sprint

`git commit -m "feat: finalizar Sprint X - Módulo [Nome]"
git tag -a "v1.X.0" -m "Release da Sprint X"`

### Commits de Finalização

`git commit -m "docs: adicionar README completo do projeto"
git commit -m "feat: adicionar middleware de logs e monitoramento"
git commit -m "config: preparar para deploy em produção"`

---
