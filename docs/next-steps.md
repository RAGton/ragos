# Próximos Passos de Desenvolvimento (Roadmap)

Este documento organiza onde continuar o desenvolvimento do **RAGOSthinclient** com foco em entregas incrementais e validação prática.

## Prioridade 1 — Fechar fases ainda em aberto

No estado atual, a documentação e os scripts indicam lacunas claras nas fases 2, 4 e 5.

### 1) Fase 2 automatizada (instalação do RAGOS-SERVER)

Hoje a instalação do Arch Linux no servidor é manual. O próximo ganho de produtividade é criar uma automação mínima para bootstrap:

- script de pós-instalação (`phase2/bootstrap-server.sh`);
- instalação de pacotes base e hardening inicial;
- configuração idempotente de hostname, SSH e utilizador administrativo;
- validação automática no final (serviços essenciais e conectividade).

### 2) Fase 4 (Golden Image)

Adicionar scripts para:

- construir/atualizar a Golden Image de forma repetível;
- instalar ambiente gráfico e dependências de thin client;
- aplicar baseline de performance (logs, cache, serviços opcionais);
- gerar uma “versão” da imagem (ex.: timestamp + changelog curto).

### 3) Fase 5 (PXE boot end-to-end)

Fechar o fluxo completo de boot:

- geração e publicação dos artefactos PXE/UEFI;
- validação de boot do cliente sem intervenção manual;
- checklist automática de falhas comuns (DHCP, TFTP, NFS, DNS, Kerberos).

---

## Prioridade 2 — Qualidade e segurança operacional

### 4) Gestão de segredos

Evitar credenciais estáticas no repositório e scripts:

- usar variáveis de ambiente ou ficheiro `.env` fora de versão;
- fornecer `*.example` para desenvolvimento;
- documentar rotação de senha de administrador AD.

### 5) Padronizar idempotência dos scripts

Garantir que scripts podem ser executados novamente sem quebrar o ambiente:

- validar pré-condições;
- separar “create/update” de “destroy”;
- adicionar `--dry-run` quando possível.

### 6) Testes de verificação por fase

Para cada fase, incluir script `verify-*` com código de saída claro:

- `0 = OK`, `1 = erro`, `2 = aviso`;
- resumo final com itens pass/fail;
- integração no fluxo de execução (rodar verificação ao terminar cada setup).

---

## Prioridade 3 — Experiência de operação e manutenção

### 7) Makefile/Taskfile para comandos comuns

Criar alvos para reduzir erros manuais:

- `make phase0`, `make phase1`, `make verify`, `make diagnose`;
- ajuda contextual (`make help`);
- execução com logs em ficheiro.

### 8) Versionamento de configurações

Evoluir os `configs/*.example` para um fluxo mais robusto:

- template + render (por ambiente);
- separação de `dev/lab/prod`;
- diffs claros em alterações sensíveis (Samba, Kerberos, DNS).

### 9) Observabilidade

Expandir monitorização já existente:

- exportar métricas para Prometheus/Grafana (opcional);
- alerta básico para indisponibilidade de AD/NFS/DHCP;
- histórico de eventos de boot PXE.

---

## Plano de execução sugerido (2 semanas)

### Semana 1

1. Implementar `phase2/bootstrap-server.sh`.
2. Criar `verify-phase2.sh`.
3. Introduzir estratégia de segredos (`.env.example` + docs).

### Semana 2

1. Implementar scripts de fase 4 (Golden Image).
2. Implementar scripts de fase 5 (PXE E2E).
3. Adicionar checklist de validação fim-a-fim e atualizar documentação principal.

---

## Critérios de “pronto” para próxima release

- fases 0→5 executáveis com mínimo de passos manuais;
- documentação alinhada com scripts reais;
- sem credenciais hardcoded;
- verificação automática com relatório consolidado;
- troubleshooting atualizado com os novos fluxos.
