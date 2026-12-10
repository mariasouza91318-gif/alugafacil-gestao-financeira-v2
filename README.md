# AlugaFácil

Protótipo responsivo de gestão financeira de casas de aluguel.

## Executar
Abra `index.html` em um navegador. Não requer instalação.

## Arquivos
- `index.html`: estrutura do painel.
- `styles.css`: estilos responsivos.
- `app.js`: interações demonstrativas.

## Recursos
Dashboard financeiro, receitas recebidas e pendentes, despesas, imóveis, marcação de aluguel recebido e emissão de recibo imprimível/salvável em PDF.

## Limitações
Protótipo front-end sem autenticação, banco de dados remoto, integração bancária, cobrança automática ou assinatura digital. Os dados de exemplo e lançamentos são temporários e não persistem ao recarregar. Para produção, conectar backend, banco de dados, controle de acesso e backups.

Referência visual/conceitual: https://github.com/themevault-net/rawstuf-auto-parts-website-template (adaptada de loja de autopeças para painel de gestão imobiliária).

## Atualização de recursos
- Layout responsivo com menu hambúrguer em telas pequenas.
- Cadastro de inquilinos com CPF, telefone, e-mail e imóvel vinculado.
- Cadastro e consulta de contratos com vigência, valor mensal e dia de vencimento.
- Relatório financeiro com exportação CSV compatível com Excel e impressão/salvamento em PDF pelo navegador.
- Persistência local dos cadastros e lançamentos via localStorage no navegador.

## Observações importantes
A persistência é local ao navegador/dispositivo e não substitui um banco de dados remoto nem sincroniza entre usuários. A exportação CSV inclui as movimentações lançadas após esta atualização; os dados demonstrativos antigos não são convertidos automaticamente em movimentações históricas. A opção PDF usa a função de impressão do navegador (selecione “Salvar como PDF”).

## Atualizações desta versão

- **Contratos:** edição dos dados do contrato e cancelamento com confirmação. Contratos cancelados permanecem no histórico e deixam de aparecer no calendário de vencimentos.
- **Calendário:** visão mensal dos vencimentos dos contratos ativos, com navegação entre meses.
- **Persistência:** armazenamento local em IndexedDB, com migração/leitura de dados anteriores do `localStorage` e cópia de segurança local para compatibilidade. Os dados permanecem neste navegador e neste dispositivo; não há sincronização entre dispositivos.
- **Tipografia:** tamanhos de textos, tabelas, botões e formulários ampliados para melhorar a leitura, mantendo os ajustes responsivos.

Para usar, extraia o ZIP e abra `index.html` em um navegador moderno. Para maior compatibilidade com IndexedDB, recomenda-se executar por um servidor local simples (por exemplo, Live Server no VS Code).
