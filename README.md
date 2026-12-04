# Viana Car System

Sistema de gestão de oficina, frotas e financeiro que substitui a planilha **VIANACAR_MANAGER** (19 abas), preservando o histórico e as regras do negócio.

**Stack:** Node.js ≥ 22.13 (HTTP + `node:sqlite`) · SQLite · front-end SPA em JavaScript puro. **Zero dependências** (nada de `npm install`). O schema (`db/schema.sql`) usa SQL padrão e é portável para PostgreSQL/Supabase quando o volume pedir.

## Executar

```bash
cd vianacar-system
cp .env.example .env            # opcional; ou exporte as variáveis abaixo
npm run import -- data/VIANACAR_MANAGER_export.md --backfill-caixa   # 1ª carga (gera relatório em data/)
ADMIN_USER=admin ADMIN_PASSWORD='uma-senha-forte' npm start          # http://localhost:3000
npm test                                                             # 5 testes (usa a planilha real)
```

- Sem `ADMIN_PASSWORD`, uma senha aleatória é gerada e exibida **uma única vez** no console.
- Reimportar: `npm run import -- <arquivo> --reset` (apaga os dados operacionais; mantém usuários).
- Novo usuário: `npm run create-user -- rhuan "Rhuan" operacional <senha>` (ou na tela **Sistema → Usuários**).
- Atrás de HTTPS use `COOKIE_SECURE=1`. Backup = copiar `data/vianacar.db` (modo WAL: copie também `-wal`/`-shm` ou pare o servidor).
- A importação também pode ser feita pela tela **Sistema → Importar planilha**. Aceita o arquivo "## Sheet name:" ou, na CLI, uma pasta com os CSVs `VIANACAR_MANAGER_<aba>.csv`.

## Mapa das 19 abas

| Aba | No sistema |
|---|---|
| Dashboard | Tela inicial (calculada ao vivo) |
| Clientes · Frotas · Motoristas · Veículos | Módulos de cadastro (CRUD, busca, filtros, CSV) |
| Perfil do Veículo | Tela "Perfil do Veículo" (consulta por placa) + botão em Veículos |
| Catálogo · Listas | Catálogo (CRUD) · Sistema → Listas |
| Ordens de Serviço · Itens OS | Módulo OS + tela de detalhe com itens, andamento e cobrança |
| Peças | Compras de Peças (gera contas a pagar no Fluxo de Caixa) |
| Manutenções · Avarias · Serviços Externos · Documentos | Módulos próprios; status calculado por data/KM |
| Financeiro · Fluxo de Caixa · Comissões Funcionários | Módulos financeiros (somente administrador) |
| Auditoria | Trilha automática de toda alteração (somente administrador) |

## Regras de negócio implementadas

- **Total OS** = Peças + Mão de obra + Acréscimo − Desconto. Peças/mão de obra vêm dos **Itens OS** (por tipo Peça/Serviço); se não houver itens do tipo, vale o lançamento direto da OS (compatível com o histórico da planilha, onde os valores estão no cabeçalho).
- **Itens:** Custo total = Qtd × Custo un.; Venda total = Qtd × Preço un.; Margem = Venda − Custo (colunas calculadas no banco).
- **OS → Financeiro:** marcar *Cobrado = SIM* cria o lançamento (Valor, Custo real, Resultado = Valor − Custo, Margem %). Mudanças na OS sincronizam o lançamento; desmarcar cancela-o. OS paga fica travada (estorne antes).
- **Financeiro → Caixa:** *Registrar recebimento* (data + forma) marca Pago, marca a OS como paga e lança ENTRADA no Fluxo de Caixa; *Estornar* (com motivo) reverte. Compras de peças geram SAÍDA (pendente/paga). **Saldo acumulado** = soma cronológica dos lançamentos pagos.
- **Comissões:** % configurável (padrão 10%) sobre a mão de obra, dividido igualmente entre os responsáveis (`RHUAN, KÁCIO`); resto de centavos ao primeiro. Pagamento em lote gera SAÍDA "Comissões" no caixa.
- **Veículos/Frotas:** KM atual sobe automaticamente (OS, serviços externos, manutenção realizada); status "Em manutenção" enquanto houver OS aberta; Total gasto = OS + serviços externos; Frota recalcula quantidade de veículos e custo acumulado. Placa inexistente numa OS cria cadastro **pendente**.
- **Alertas:** OS finalizadas sem cobrança · cobradas e não pagas · manutenções atrasadas (por data ou KM) · documentos vencidos/próximos (30 dias) · avarias abertas · qualidade de dados.
- **Auditoria:** cadastro, edição (valor anterior/novo), mudança de status, pagamento, estorno, exclusão, exportação e login.

## Perfis (RBAC)

- **Administrador:** tudo, incluindo financeiro, caixa, comissões, auditoria, usuários, listas, importação, exclusões e estornos.
- **Operacional (mecânico/consultor):** cadastros, OS e itens, avarias, manutenções, documentos, serviços externos, consultas. Não vê custos, margens, cobrança, financeiro, caixa, comissões nem auditoria; preços dos itens vêm do catálogo; não cancela/exclui; OS cobrada fica travada. As restrições são aplicadas **no servidor** (campos removidos das respostas e ignorados nas gravações).

## Segurança

Senhas com scrypt; sessão em cookie HttpOnly/SameSite=Strict (12 h); proteção CSRF por cabeçalho; limite de tentativas de login; SQL 100% parametrizado; CSP restritiva e renderização sem `innerHTML`; exportação CSV protegida contra injeção de fórmula.

## Limpeza feita na importação

Veja o relatório gerado em `data/relatorio-importacao-*.md`: banners e botões "← Voltar", ~1.300 linhas zeradas, linhas-modelo (placa `ABC-1234`), placas com/sem hífen unificadas, moeda `R$ 1.000,00`, KM `112.584`, datas `dd/mm/aaaa`, status fora da lista (`Com Cliente`, `PARADO NA OFICINA`) e conciliação com os totais do Dashboard da planilha.

## Estrutura

```
db/schema.sql        modelo relacional
src/importer.js      leitura, limpeza e conciliação da planilha
src/services.js      regras: OS→Financeiro→Caixa→Comissões, agregados, dashboard, alertas
src/meta.js          definição declarativa dos módulos/campos/permissões
src/routes.js        API REST (CRUD genérico + endpoints de negócio)
src/server.js        HTTP, sessão, segurança, arquivos estáticos
public/              interface (index.html, app.js, style.css)
scripts/             import.js, create-user.js
test/                testes automatizados
```

## Entrada com confirmação facial (biometria do aparelho)

- Após o primeiro login com usuário e senha, o sistema oferece **"Lembrar este aparelho"**. Ao aceitar, o aparelho registra uma *passkey* (WebAuthn) e passa a pedir **apenas a confirmação facial** (Face ID / reconhecimento facial / digital do próprio aparelho) nas próximas entradas.
- Nenhum dado biométrico sai do aparelho nem é armazenado: o servidor guarda só a chave pública da passkey (tabela `passkeys`).
- Perfis continuam valendo: **admin** vê tudo; **operacional** não vê campos/ações restritos (valores financeiros sensíveis, custos, usuários etc.).
- Requer **HTTPS** (ou `localhost`). Em produção defina em `.env`:
  - `ORIGIN=https://seu-dominio.com.br`
  - `RP_ID=seu-dominio.com.br`
- "Sair" não dispara a biometria automaticamente; redefinir a senha ou desativar um usuário apaga as passkeys e sessões dele. Cada pessoa pode remover o aparelho em *Biometria* no menu.
