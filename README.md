# Kit de Boas-vindas · Brado Seguros

Página de onboarding de comunicação e marca da Brado Seguros. Reúne, num só lugar, tudo o que uma pessoa nova no time precisa para se apresentar com a identidade da Brado desde o primeiro dia:

- Capas de LinkedIn (6 versões)
- Assinatura de e-mail (pedido ao Marketing)
- Template de apresentação no Canva
- **Skill do Claude** que gera apresentações no padrão da marca
- Fundos para videochamada (escritório, claro e Natal)
- Guia de uso da marca (PDF) e logos oficiais

A página é um único `index.html` estático, sem build e sem dependências: dá para publicar direto no GitHub Pages.

## Estrutura

```
.
├── index.html                 # a página (textos e lista de materiais no topo do <script>)
├── marca/                     # logo e foto usados no cabeçalho da página
├── previas/                   # imagens leves exibidas nos cards
├── arquivos/                  # arquivos originais para download
└── skill/
    ├── brado-apresentacoes/   # código-fonte da skill do Claude
    ├── brado-apresentacoes.skill   # skill empacotada (é o que se baixa na página)
    └── exemplo-apresentacao.pptx   # apresentação de exemplo gerada pela skill
```

## Publicar no GitHub Pages

1. Crie um repositório no GitHub e envie estes arquivos:
   ```bash
   git remote add origin https://github.com/<sua-conta>/kit-boas-vindas-brado.git
   git push -u origin main
   ```
2. No repositório, abra **Settings › Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Em um ou dois minutos a página fica no ar em `https://<sua-conta>.github.io/kit-boas-vindas-brado/`.

> **Atenção à privacidade:** a página traz o WhatsApp do Marketing e a prévia da assinatura com foto, e-mail e telefone do CEO. Num repositório público, qualquer pessoa vê esses dados. Se preferir restringir, use um repositório privado (o GitHub Pages em repositório privado exige plano pago) ou troque esses itens antes de publicar.

## Adicionar ou trocar um material

Tudo é editado no topo do `<script>` do `index.html`:

- `CONFIG`: título e subtítulo da página.
- `CATEGORIAS`: filtros exibidos.
- `MATERIAIS`: um bloco por card. Copie um bloco existente e ajuste:
  - `previa`: imagem do card, em `previas/` (JPG ~800×500 px)
  - `arquivo`: arquivo para baixar, em `arquivos/`
  - ou `link`: endereço externo (Drive, Canva…), que abre em nova aba

Os downloads usam o próprio navegador, então funcionam em qualquer hospedagem estática.

## Skill do Claude: apresentações Brado

A pasta `skill/brado-apresentacoes` é uma skill do Claude. Com ela instalada, basta pedir algo como:

> Monte uma apresentação de 10 slides sobre seguro de cargas para transportadoras pequenas.

O Claude escreve o conteúdo, monta o roteiro e gera um `.pptx` 16:9 com logo, cores (Marinho `#060857`, Verde `#008675`, Claro `#F5F5F5`), fontes (Inria Serif e Inter), marca d'água do símbolo e rodapé padronizados. Veja `skill/exemplo-apresentacao.pptx`.

**Instalar no Claude (app ou claude.ai):** baixe `skill/brado-apresentacoes.skill` e envie na área de Skills das configurações do Claude. A disponibilidade de skills personalizadas depende do plano e das configurações da sua organização.

**Instalar no Claude Code:** copie a pasta para o diretório de skills:
```bash
cp -r skill/brado-apresentacoes ~/.claude/skills/
```

**Usar o gerador sem o Claude:**
```bash
pip install python-pptx pillow
python3 skill/brado-apresentacoes/scripts/gerar_apresentacao.py \
  skill/brado-apresentacoes/references/exemplo-roteiro.json minha-apresentacao.pptx
```
O formato do roteiro está em `skill/brado-apresentacoes/references/roteiro.md`.

Para ver as fontes certas, instale **Inria Serif** e **Inter** (gratuitas no Google Fonts). Sem elas, o PowerPoint usa fontes parecidas.

### Atualizar a skill empacotada

Depois de editar algo em `skill/brado-apresentacoes/`, gere o `.skill` de novo:
```bash
cd skill && rm -f brado-apresentacoes.skill && zip -r brado-apresentacoes.skill brado-apresentacoes -x "*/__pycache__/*"
```

## Dúvidas

Sobre uso da marca, fale com o time de Marketing.
