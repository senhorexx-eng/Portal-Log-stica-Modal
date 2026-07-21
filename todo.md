# Portal Logística — ArcelorMittal Pecém

## TODO

### Banco de Dados & Backend
- [x] Schema: tabela `agendamentos` com todos os campos necessários
- [x] Schema: tabela `fotos_agendamento` para armazenar referências de fotos no S3
- [x] Gerar e aplicar migration SQL
- [x] Procedures tRPC: criar agendamento (transportadora)
- [x] Procedures tRPC: listar agendamentos (por empresa ou todos)
- [x] Procedures tRPC: atualizar status do agendamento (gestor)
- [x] Procedures tRPC: fazer check-in do motorista (público)
- [x] Procedures tRPC: upload de fotos (gestor)
- [x] Procedures tRPC: excluir agendamento
- [x] Procedures tRPC: editar agendamento

### Frontend — Identidade Visual
- [x] Configurar fontes Oswald + Inter no index.html
- [x] Atualizar index.css com paleta ArcelorMittal (laranja #FF8C00, grafite #1A1A1A)
- [x] Componente PortalBrand (logo ArcelorMittal Pecém)

### Frontend — Login
- [x] Tela de login com dois perfis: Transportadora e Gestor
- [x] Seleção de empresa (CIPALAM / CEMAÇO) para transportadora
- [x] Credenciais fixas por empresa
- [x] Botão de acesso à consulta pública do motorista

### Frontend — Transportadora
- [x] Formulário de cadastro de agendamento (motorista, CPF, telefone, placa, tipo veículo, placas de aço, data, horário)
- [x] Tabela de agendamentos da empresa com status, check-in, editar e excluir
- [x] Exportação de agendamentos em Excel
- [x] Geração de Ordem de Coleta individual (Excel)

### Frontend — Gestor
- [x] Seleção de agendamento para atualização
- [x] Fluxo de 10 status (Aguardando expedição de placas → Finalizado)
- [x] Seleção de supervisor ArcelorMittal responsável
- [x] Upload de até 5 fotos por agendamento
- [x] Galeria de evidências com visualização ampliada
- [x] Contadores de capacidade (fotos usadas / limite)
- [x] Tabela completa de todos os agendamentos com exportação Excel
- [x] Botão finalizar carregamento

### Frontend — Consulta Pública (Motorista)
- [x] Busca por ID do agendamento ou listagem geral
- [x] Exibição de status atual e dados do agendamento
- [x] Check-in via confirmação de CPF
- [x] Exibição das regras de segurança da usina

### Testes
- [x] Testes vitest para procedures tRPC principais

### Melhorias — Profissionalização
- [x] Integrar logo oficial ArcelorMittal em todas as páginas (Home, Transportadora, Gestor, Motorista)


### Atualizações Solicitadas
- [ ] Adicionar supervisor Max Reis (85) 98780-4138
- [ ] Expandir consulta do motorista com número, peso individual, peso total e comprimento das placas de aço
- [ ] Adicionar campos de peso individual e comprimento no cadastro da transportadora
