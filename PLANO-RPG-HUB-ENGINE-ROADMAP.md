# RPG Hub — plano de evolução e engine de sistemas

**Estado da aplicação:** projeto independente, site estático publicado no GitHub Pages, com um `index.html` que reúne HTML, CSS e JavaScript. Firebase Authentication + Realtime Database são usados para login e partes da mesa. Muitos recursos continuam apenas locais no navegador.

**Objetivo:** evoluir o Hub por etapas seguras, gratuitas sempre que possível, mantendo visual e código originais. A lista abaixo é um plano, não uma afirmação de que esses recursos já existem.

## Princípios do projeto

- Não copiar código, interface, textos, imagens, livros, bancos de dados, nomes de conteúdo proprietário ou materiais de Roll20, Foundry, World Anvil, Kanka, Inkarnate, Donjon e outros. Aproveitar apenas ideias gerais de fluxo e funções.
- Priorizar funções que sejam úteis em sistemas e gêneros diferentes; adaptar cada sistema por estrutura de dados revisável, não fingir que uma regra genérica funciona para todos.
- “Gratuito” significa evitar dependência paga obrigatória e escolher ferramentas open-source/sem custo inicial. Não promete hospedagem, Firebase, armazenamento, tráfego, builds ou API sem limites ou sem custo futuro. Reavaliar cotas e termos antes de cada recurso online.
- Separar recursos locais e sincronizados; mostrar onde cada dado vive, limites de arquivo e como fazer backup/exportação.
- Nunca executar JavaScript, scripts, macros ou plugins fornecidos em arquivos de usuários. Preferir dados declarativos e regras limitadas.
- Não remover nem migrar dados pessoais locais silenciosamente. Fazer backup antes de mudanças e testar migração com cópias descartáveis.
- A autorização deve ser aplicada no servidor (Firebase Rules), não só ocultando botões na interface.

## Inventário de ideias trazidas pelo Elias

As categorias são referências de produto; o Hub pode oferecer só subconjuntos originais. Parte dessas capacidades é paga, depende de serviço externo ou não cabe no orçamento atual.

### Mesa virtual e ferramentas do mestre

Roll20, Foundry VTT, Fantasy Grounds, Owlbear Rodeo e Alchemy inspiram: campanhas/salas, fichas, iniciativa, mapas, handouts, visão do jogador, notas privadas, música e extensões. O Hub ainda não é uma VTT sincronizada completa. Mapas interativos compartilhados, névoa de guerra, combate automatizado, chat, voz e vídeo exigem backend, testes, largura de banda, segurança e, no caso de mídia em tempo real, infraestrutura adicional.

### Organização de mundos e campanhas

World Anvil, Kanka e LegendKeeper inspiram um caderno relacionado para NPCs, locais, grupos, missões, eventos, sessões, notas e cronologia. Planejar ligações e busca antes de construir artigos ilimitados ou colaboração. Privacidade, exportação e permissões devem ser projetadas primeiro.

### Mapas e materiais visuais

Inkarnate e Dungeon Scrawl inspiram criação/importação e anotação de mapas; Hero Forge é modelagem 3D externa; Token Stamp 2 inspira tokens 2D. O Hub pode começar com marcadores em imagens que o usuário tem direito de usar e uma exportação simples. Não copiar bibliotecas de assets de terceiros nem redistribuir mapas, modelos ou imagens sob licenças restritas. Editor de mapas completo e 3D não são etapa inicial.

### Áudio e comunicação

Syrinscape, Tabletop Audio e Discord devem começar como links/ferramentas externas. A lista local de links de música já existente não é integração, player de áudio sincronizado ou licença para copiar trilhas. Chat público, voz, vídeo e compartilhamento de tela exigem moderação, privacidade e recursos de servidor; não prometer serviço grátis/ilimitado.

### Fichas, regras e criatividade

D&D Beyond e Demiplane inspiram fluxos de ficha por sistema e campanhas; Canva e Obsidian são ferramentas externas de criação/notas; Donjon inspira categorias de geradores originais. Conteúdo oficial/pago e assets de terceiros permanecem nos serviços/fontes licenciados. O Hub pode apontar para links, sem copiar livros, regras textuais ou dados de geradores sem licença explícita.

## Situação confirmada hoje

- Site e app/PWA: https://glias2.github.io/rpg-hub/ — são a mesma aplicação web, não um instalador nativo.
- Código atual: `index.html`, `manifest.json`, ícones e `CHANGELOG.md`; sem pipeline de build Node/TypeScript, sem app APK/EXE/AppImage publicado.
- Existem fichas genéricas, modelos locais de teste de Os Mortos Estão Chegando e Brutal: Corte Rápido, campos personalizados, rolagens configuráveis, geradores locais simples, biblioteca no navegador, notas locais, links de música, iniciativa local e operações básicas de mesa com Firebase.
- Modelos e arquivos locais não são automaticamente compartilhados. Arquivos usam IndexedDB local; outras preferências/campos usam localStorage. Limpar os dados do navegador pode perdê-los.
- Login inclui Firebase email/senha e Google popup. Um wrapper nativo pode ter origem, armazenamento e popup de login diferentes.
- O seletor Windows/Linux/Android ainda informa que não há builds disponíveis. Não há APK nem instaladores publicados.
- As notas de continuidade contêm alertas prévios sobre controle de participantes em mesas. Revisar a configuração atual das Firebase Rules no Console antes de alterar compartilhamento. Uma auditoria anterior não substitui novo teste.

## Ordem de execução proposta

### Fase 0 — base segura (bloqueio para novos recursos compartilhados)

1. Fixar uma revisão e manter backups verificáveis dos arquivos de origem.
2. Testar as Firebase Rules num projeto/emulador isolado: visitante, jogador autorizado, mestre e usuário autenticado fora da mesa.
3. Criar controle explícito de membros e papéis (mestre/jogador) antes de expor dados privados; validar autorização para cada caminho e operação.
4. Definir limites e validações no servidor: formato, tamanho e propriedade das fichas/objetos; recusar escrita arbitrária no nó inteiro quando só uma ficha individual é necessária.
5. Instrumentar testes negativos e documentar regras. Não habilitar chat, handouts secretos ou dados compartilhados antes dos testes.
6. Criar exportação/backup de dados locais antes de qualquer migração.

**Saída da fase:** testes de regras passando e guia de recuperação. Não apagar mesas antigas nem mudar a estrutura pública sem migração planejada.

### Fase 1 — interface mais limpa e acessível

- Manter a página de entrada visualmente simples, apresentar próximos passos e separar descoberta de uso avançado.
- Recolher por padrão apenas configurações e upload/ações pouco frequentes; mostrar resumos curtos e deixar controles acessíveis com teclado/leitor de tela.
- Reduzir duplicação de instruções e agrupar ferramentas em etapas sem reordenar ou esconder recursos de forma irreversível.
- Testar desktop, tela estreita, temas claro/escuros, navegação por teclado, foco, texto ampliado e áreas com nomes de arquivo longos.
- Não trocar armazenamento ou limpar dados na atualização visual.

**Primeira intervenção candidata:** manter fechados, na abertura, os painéis “Configurar sistemas próprios” e “Adicionar e ver arquivos”; polir `summary` como controle de expandir/recolher. Validar que todos os outros painéis, ações e rotas continuam acessíveis.

### Fase 2 — engine/adaptadores gratuitos: núcleo declarativo offline-first

“Engine grátis” significa código e formato de dados sem licença paga obrigatória; hospedagem/sincronização continuam sendo um custo potencial separado.

#### Fronteira entre engine e adaptadores

- **Runtime da engine:** interpreta uma especificação de sistema validada, monta a ficha, valida entrada e calcula expressões permitidas. Implementação JavaScript modular, sem executar código do adaptador.
- **Adaptador de sistema:** pacote JSON versionado com metadados e esquemas de campos; pode ser criado/editado manualmente na interface e exportado/importado. Arquivos do usuário não se tornam scripts executáveis.
- **Dados da ficha:** armazenam `adapterId`, `adapterVersion` e valores, sem copiar texto integral de livro protegido.

#### Esquema mínimo proposto

Cada adaptador declara:

- `schemaVersion` (formato do arquivo), `id`, `version`, idioma, nome, autor/créditos, origem/documentação e nota de licença/uso.
- Entidades e folhas (por exemplo, personagem) e grupos de campos.
- Tipos de campo permitidos: texto curto/long, número inteiro/decimal, booleano, seleção com opções declaradas e recurso atual/máximo.
- Regras declarativas com vocabulário pequeno: valores derivados e testes de validação; operações permitidas como `+`, `-`, `*`, `/`, comparação e booleanos, conforme especificação. Sem `eval`, `Function`, event handlers, HTML, URL dinâmica executável ou importação remota de scripts.
- Dados de teste (`testCases`) para valores esperados e casos inválidos; engine rejeita esquemas desconhecidos ou demasiado grandes.
- Rolagens por gramática explícita (ex.: `2d6+FOR`): tokenizer/parser próprio, quantidade e lados limitados, modificadores finitos e teste; sem interpolação JavaScript. RNG e seus limites informados com honestidade.

#### API conceptual, ainda não código publicado

- `validateAdapter(definition) -> errors[]`
- `renderCharacterForm(adapter, values)`
- `validateCharacter(adapter, values) -> errors[]`
- `evaluateExpression(expression, values, context) -> result`
- `roll(expression, values, randomSource) -> breakdown`
- `migrateAdapter(oldVersion, newVersion, values)` (só se uma migração explícita, testada e reversível existir)

Não prometer API estável antes de testes e documentação.

#### Evolução segura

1. Inventariar o formato local atual e fazer backup/export de uma ficha de teste.
2. Criar esquema versionado com campos existentes; leitura legacy/adaptador em modo compatível antes de gravar qualquer conversão.
3. Criar parser de rolagem e testes com vetores conhecidos; rejeitar fórmulas fora da gramática.
4. Adicionar preview da ficha e validação de configuração antes de salvar.
5. Exportar/importar JSON validado, com limite de bytes e resumo das mudanças antes de substituir qualquer ficha.
6. Só depois portar manualmente os modelos priorizados pelo Elias (Os Mortos Estão Chegando e Brutal) com as regras/campos que ele revisar. Não inferir regra ausente e não incluir livros/PDFs/arte protegidos.

#### Não executar na primeira engine

- Macros JavaScript, plugins instalados a partir de uploads, linguagem Turing-completa, automação completa de sistemas de terceiros, consulta automática de livros por IA, rolagens com autoridade antifraude, marketplace ou pacotes proprietários.
- Não confundir adapter/schema com os dados que usuários têm licença de distribuir.

### Fase 3 — caderno de campanha e exportação

- Entradas locais para NPC, local, facção, missão, sessão e nota; identificadores estáveis e links entre registros.
- Busca local, export/import versionado, confirmação e prévia de conflitos. Backup antes de substituir qualquer coisa.
- Primeiro uma campanha pessoal/local; colaboração depois de Fase 0.

### Fase 4 — mapas e mesa compartilhada

- Imagem própria com marcadores vinculados a entradas locais; ferramentas de revelar/ocultar ficam apenas como visualização local até permissões seguras.
- Depois de segurança validada: roles, visibilidade privada/para jogadores, diff/registro de atualização, controles contra uploads abusivos e limites de quotas.
- Mapas/fog, comunicação sincronizada, notas secretas e chat só depois de leitura/escrita autorizadas e testes negativos. Considerar orçamento/tráfego real antes de sincronizar imagens.

### Fase 5 — integração externa e áudio

- Continuar oferecendo links para áudio, mapas, design 3D, Discord e geradores externos.
- Para cada integração: fonte oficial, licença, API/termos, privacidade, dependência de conta e custo. Não capturar/proxy/re-hospedar mídia sem autorização.

### Fase 6 — aplicativos nativos

- Comparar PWA atual com Capacitor/TWA e empacotamento desktop por Electron/Tauri; escolher só após protótipo isolado.
- Antes de release: login Google/email funcional no WebView, armazenamento/migração auditado, dados antigos preservados e restauráveis, atualização/links externos testados, política de privacidade e assinatura/build reprodutível.
- APK de debug é apenas teste; build de produção exige assinatura mantida em segredo, controlada pelo Elias. Não subir keystore para GitHub nem depender de chave efêmera.
- Windows/Linux/Android só ganham botões de download quando há arquivos reais, verificados e instruções de versão/arquitetura. A PWA pode continuar alternativa separada.

## Sugestões de testes por PR

- Lint/sintaxe JS e JSON; HTML com IDs únicos e links/rotas testados.
- Snapshot/fixture de uma ficha antiga preservada antes e depois de cada mudança.
- Testes de segurança negativos para regras Firebase em isolamento; nunca validar com conta de usuário real numa mesa de produção.
- Testes de expressão: limites e entradas malformadas, string injection, expressão enorme e operador não permitido.
- Testes de export/import: JSON corrompido, esquema futuro, duplicatas, tamanho excessivo, prévia e cancelamento; cancelamento não pode gravar nada.
- Testes de navegação por teclado/contraste/responsivo e preferência `prefers-reduced-motion`.
- Marcar no histórico: **feito**, **testado isoladamente**, **publicado**, **não testado em aparelho**.

## Próximo passo recomendado

Concluir e testar a pequena mudança visual de painéis avançados recolhidos sem tocar no armazenamento; em paralelo manter este documento como plano de produto. Depois, fazer um PR isolado de exportação/backup local e só então especificar/implementar o parser declarativo da engine. Nenhum recurso deve ser chamado de sincronizado ou seguro para multiplayer até as regras e os testes provarem isso.
