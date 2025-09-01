# Aula: Git e GitHub - Controle de Versão e Colaboração

**Duração:** 3,5 horas

## Objetivos da Aula

- Compreender o que é controle de versão e sua importância
- Aprender os conceitos fundamentais do Git
- Dominar os comandos básicos do Git
- Entender o que é GitHub e como utilizá-lo
- Criar e gerenciar repositórios
- Trabalhar com branches e colaboração
- Aplicar o conhecimento em projetos práticos

## Estrutura da Aula

### Parte 1: Teoria e Conceitos (45 min)

#### O que é Controle de Versão?
- **Definição:** Sistema que registra mudanças em arquivos ao longo do tempo
- **Analogia:** Como um "histórico de versões" do Google Docs, mas muito mais poderoso
- **Problemas que resolve:**
  - Perda de código
  - Conflitos em trabalho em equipe
  - Dificuldade para voltar a versões anteriores
  - Falta de backup e sincronização

#### Git vs GitHub
- **Git:** Sistema de controle de versão (software)
- **GitHub:** Plataforma online para hospedar repositórios Git
- **Analogia:** Git é como o Word, GitHub é como o Google Drive

#### Conceitos Fundamentais
- **Repositório (Repository):** Pasta do projeto com histórico de versões
- **Commit:** "Foto" do projeto em um momento específico
- **Branch:** Linha de desenvolvimento paralela
- **Merge:** Juntar mudanças de diferentes branches
- **Clone:** Copiar repositório remoto para local
- **Push:** Enviar mudanças locais para repositório remoto
- **Pull:** Baixar mudanças do repositório remoto

### Parte 2: Configuração e Comandos Básicos (60 min)

#### Instalação e Configuração
```bash
# Verificar se Git está instalado
git --version

# Configurar nome e email (obrigatório)
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@exemplo.com"

# Verificar configurações
git config --list
```

#### Comandos Básicos
```bash
# Inicializar repositório
git init

# Verificar status
git status

# Adicionar arquivos ao staging
git add arquivo.txt
git add .  # adiciona todos os arquivos

# Fazer commit
git commit -m "Mensagem descritiva"

# Ver histórico de commits
git log
git log --oneline  # versão resumida

# Ver diferenças
git diff
git diff --staged
```

#### Trabalhando com Arquivos
```bash
# Remover arquivo do Git (mas manter no sistema)
git rm --cached arquivo.txt

# Remover arquivo completamente
git rm arquivo.txt

# Mover/renomear arquivo
git mv arquivo_antigo.txt arquivo_novo.txt

# Desfazer mudanças não commitadas
git checkout -- arquivo.txt

# Voltar para commit anterior
git reset --hard HEAD~1
```

### Parte 3: GitHub e Repositórios Remotos (45 min)

#### Criando Conta no GitHub
1. Acessar [github.com](https://github.com)
2. Criar conta gratuita
3. Verificar email
4. Configurar perfil básico

#### Conectando Git Local com GitHub
```bash
# Adicionar repositório remoto
git remote add origin https://github.com/usuario/repositorio.git

# Verificar repositórios remotos
git remote -v

# Enviar código para GitHub (primeira vez)
git push -u origin main

# Enviar mudanças subsequentes
git push

# Baixar mudanças do GitHub
git pull
```

#### Clonando Repositórios
```bash
# Clonar repositório existente
git clone https://github.com/usuario/repositorio.git

# Clonar para pasta específica
git clone https://github.com/usuario/repositorio.git minha-pasta
```

### Parte 4: Branches e Colaboração (60 min)

#### Trabalhando com Branches
```bash
# Listar branches
git branch

# Criar nova branch
git branch nova-funcionalidade

# Mudar para branch
git checkout nova-funcionalidade

# Criar e mudar para branch (comando combinado)
git checkout -b outra-funcionalidade

# Fazer merge de branch
git checkout main
git merge nova-funcionalidade

# Deletar branch
git branch -d nova-funcionalidade
```

#### Fluxo de Trabalho Básico
1. **Criar branch** para nova funcionalidade
2. **Desenvolver** na branch
3. **Fazer commits** das mudanças
4. **Fazer merge** na branch principal
5. **Deletar** branch da funcionalidade

#### Resolvendo Conflitos
```bash
# Quando há conflito no merge
git merge feature-branch

# Git mostra arquivos em conflito
# Editar arquivos manualmente
# Remover marcadores de conflito (<<<<, ====, >>>>)

# Adicionar arquivos resolvidos
git add arquivo-resolvido.txt

# Finalizar merge
git commit
```

### Parte 5: Projeto Prático (20 min)

#### Projeto: Site Pessoal com Git/GitHub
1. **Criar repositório** no GitHub
2. **Clonar** para máquina local
3. **Desenvolver** site HTML simples
4. **Fazer commits** incrementais
5. **Criar branch** para nova seção
6. **Fazer merge** das mudanças
7. **Publicar** no GitHub Pages

## Slides da Aula

### Slide 1: Título
**Git e GitHub - Controle de Versão e Colaboração**
- Fundamentos de Desenvolvimento
- Duração: 3,5 horas

### Slide 2: Por que usar Controle de Versão?
**Problemas Comuns:**
- "Funcionava ontem, hoje não funciona mais"
- "Onde está a versão que funcionava?"
- "Quem mudou este código?"
- "Como juntar o trabalho de toda a equipe?"

**Solução:** Git + GitHub

### Slide 3: Git vs GitHub
| Git | GitHub |
|-----|--------|
| Software local | Plataforma online |
| Controle de versão | Hospedagem de repositórios |
| Funciona offline | Requer internet |
| Gratuito | Gratuito (com limitações) |

### Slide 4: Conceitos Fundamentais
- **Repository:** Pasta do projeto + histórico
- **Commit:** Snapshot do projeto
- **Branch:** Linha de desenvolvimento
- **Merge:** Juntar branches
- **Remote:** Repositório online

### Slide 5: Fluxo Básico do Git
```
Working Directory → Staging Area → Repository
     (git add)         (git commit)
```

### Slide 6: Comandos Essenciais
```bash
git init          # Inicializar repositório
git add .         # Adicionar arquivos
git commit -m ""  # Salvar mudanças
git push          # Enviar para GitHub
git pull          # Baixar do GitHub
```

### Slide 7: Trabalhando com Branches
```bash
git branch feature    # Criar branch
git checkout feature  # Mudar para branch
git merge feature     # Juntar branches
```

### Slide 8: Boas Práticas
- **Commits frequentes** com mensagens claras
- **Uma funcionalidade** por branch
- **Testar** antes de fazer merge
- **Não commitar** arquivos desnecessários
- **Usar .gitignore** para excluir arquivos

## Atividades Práticas

### Atividade 1: Primeiro Repositório

#### Objetivo
Criar seu primeiro repositório Git e conectá-lo ao GitHub.

#### Passos
1. **Criar pasta do projeto**
```bash
mkdir meu-primeiro-repo
cd meu-primeiro-repo
```

2. **Inicializar Git**
```bash
git init
```

3. **Criar arquivo README**
```bash
echo "# Meu Primeiro Repositório" > README.md
```

4. **Fazer primeiro commit**
```bash
git add README.md
git commit -m "Adicionar README inicial"
```

5. **Conectar com GitHub**
- Criar repositório no GitHub
- Conectar repositório local
```bash
git remote add origin https://github.com/SEU_USUARIO/meu-primeiro-repo.git
git push -u origin main
```

### Atividade 2: Site Pessoal com Versionamento

#### Objetivo
Desenvolver um site pessoal simples aplicando conceitos de Git.

#### Estrutura do Projeto
```
site-pessoal/
├── index.html
├── style.css
├── script.js
└── README.md
```

#### HTML Base (index.html)
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu Site Pessoal</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Seu Nome</h1>
        <nav>
            <ul>
                <li><a href="#sobre">Sobre</a></li>
                <li><a href="#projetos">Projetos</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
        </nav>
    </header>
    
    <main>
        <section id="sobre">
            <h2>Sobre Mim</h2>
            <p>Sua descrição aqui...</p>
        </section>
        
        <section id="projetos">
            <h2>Meus Projetos</h2>
            <div class="projeto">
                <h3>Projeto 1</h3>
                <p>Descrição do projeto...</p>
            </div>
        </section>
        
        <section id="contato">
            <h2>Contato</h2>
            <p>Email: seu.email@exemplo.com</p>
        </section>
    </main>
    
    <script src="script.js"></script>
</body>
</html>
```

#### Fluxo de Desenvolvimento
1. **Commit inicial** com estrutura básica
2. **Branch "estilo"** para adicionar CSS
3. **Branch "interatividade"** para adicionar JavaScript
4. **Merge** das branches na main
5. **Deploy** no GitHub Pages

### Atividade 3: Colaboração em Equipe

#### Objetivo
Simular trabalho em equipe usando Git e GitHub.

#### Cenário
Equipe de 3 pessoas desenvolvendo um projeto:
- **Pessoa A:** Responsável pelo HTML
- **Pessoa B:** Responsável pelo CSS
- **Pessoa C:** Responsável pelo JavaScript

#### Fluxo de Trabalho
1. **Fork** do repositório principal
2. **Clone** do fork pessoal
3. **Criar branch** para sua parte
4. **Desenvolver** funcionalidade
5. **Push** para seu fork
6. **Pull Request** para repositório principal
7. **Code Review** e merge

### Atividade 4: Resolvendo Conflitos

#### Objetivo
Aprender a resolver conflitos de merge.

#### Simulação de Conflito
1. **Duas pessoas** editam o mesmo arquivo
2. **Commits** simultâneos em branches diferentes
3. **Merge** gera conflito
4. **Resolução manual** do conflito
5. **Commit** da resolução

## Comandos de Referência Rápida

### Configuração Inicial
```bash
git config --global user.name "Seu Nome"
git config --global user.email "email@exemplo.com"
```

### Repositório Local
```bash
git init                    # Inicializar repositório
git status                  # Ver status dos arquivos
git add arquivo.txt         # Adicionar arquivo específico
git add .                   # Adicionar todos os arquivos
git commit -m "mensagem"    # Fazer commit
git log                     # Ver histórico
```

### Repositório Remoto
```bash
git remote add origin URL   # Conectar com repositório remoto
git push -u origin main     # Enviar pela primeira vez
git push                    # Enviar mudanças
git pull                    # Baixar mudanças
git clone URL               # Clonar repositório
```

### Branches
```bash
git branch                  # Listar branches
git branch nome             # Criar branch
git checkout nome           # Mudar para branch
git checkout -b nome        # Criar e mudar para branch
git merge nome              # Fazer merge
git branch -d nome          # Deletar branch
```

### Desfazer Mudanças
```bash
git checkout -- arquivo     # Desfazer mudanças não commitadas
git reset HEAD arquivo      # Remover do staging
git reset --hard HEAD~1     # Voltar 1 commit
```

## Arquivo .gitignore

### Exemplo de .gitignore
```
# Arquivos do sistema
.DS_Store
Thumbs.db

# Dependências
node_modules/
vendor/

# Arquivos de configuração
.env
config.local.js

# Arquivos de build
dist/
build/
*.min.js
*.min.css

# Logs
*.log
logs/

# Arquivos temporários
*.tmp
*.temp
```

## GitHub Pages

### Publicar Site no GitHub Pages
1. **Repositório público** no GitHub
2. **Settings** → **Pages**
3. **Source:** Deploy from a branch
4. **Branch:** main
5. **Folder:** / (root)
6. **Save**

Seu site estará disponível em:
`https://SEU_USUARIO.github.io/NOME_DO_REPOSITORIO`

## Recursos Adicionais

### Links Úteis
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Interactive Git Tutorial](https://learngitbranching.js.org/)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

### Ferramentas Visuais
- **GitHub Desktop:** Interface gráfica para Git
- **GitKraken:** Cliente Git visual
- **VS Code:** Integração nativa com Git
- **SourceTree:** Cliente Git gratuito

### Próximos Passos
- **GitHub Actions:** Automação e CI/CD
- **Git Flow:** Metodologia de branches
- **Semantic Versioning:** Versionamento semântico
- **Open Source:** Contribuir para projetos

## Resumo da Aula

### Conceitos Aprendidos
- ✅ Controle de versão e sua importância
- ✅ Diferença entre Git e GitHub
- ✅ Comandos básicos do Git
- ✅ Criação e gerenciamento de repositórios
- ✅ Trabalho com branches
- ✅ Colaboração em equipe
- ✅ Resolução de conflitos

### Comandos Essenciais
```bash
git init
git add .
git commit -m "mensagem"
git push
git pull
git branch
git checkout
git merge
```

### Fluxo de Trabalho
1. **Inicializar** ou **clonar** repositório
2. **Criar branch** para nova funcionalidade
3. **Desenvolver** e **fazer commits**
4. **Fazer merge** na branch principal
5. **Enviar** para repositório remoto

Esta aula fornece uma base sólida para começar a usar Git e GitHub em projetos de desenvolvimento, com foco na prática e aplicação real dos conceitos.

