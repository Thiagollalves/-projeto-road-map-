---
name: antivirus-windows
description: Guia prático para projetar e implementar um antivírus de código aberto para Windows 11. Use quando precisar orientar a criação de uma solução com monitoramento em tempo real, varredura sob demanda, atualizações de assinaturas e heurísticas, integração com o kernel (minifilter/kernel callbacks), saneamento e estratégias de teste/telemetria.
---

# Visão geral
1. Priorize a criação de uma arquitetura modular: separe o monitor em tempo real, o scanner programado, o núcleo de análise heurística e a interface de operação (CLI/GUI).
2. Trabalhe com APIs e drivers compatíveis com Windows 11 (minifilter, Windows Filtering Platform) mantendo segregação firme entre kernel e espaço de usuário.
3. Documente contratos de assinatura de binários e regras heurísticas para que colaboradores tenham visibilidade total.

# Arquitetura recomendada
- **Monitor em tempo real:** implemente um minifilter (usando FltRegisterFilter) para interceptar leituras/gravações e enviar hashes ao motor de análise; considere utilizar callbacks de processos via ETW/WMI para rastrear novos processos.
- **Motor de varredura:** mantenha um banco local de assinaturas versionadas que carregue na inicialização, com suporte a atualizações delta.
- **Pipeline de análise:** combine metadados do arquivo (permissões, imports, execução empacotada) com várias camadas de regras (assinaturas, YARA, heurísticas comportamentais) antes de tomar decisões.
- **Interface de administração:** exponha configurações de exclusões, política de quarentena, logs e atualizações via CLI/GUI (PowerShell, WinUI, Electron), permitindo automação.

# Detecção e bloqueio
1. **Assinaturas e hashes:** monte uma base de hashes (SHA-256, PE hash) e mantenha listas brancas dos binários legítimos do sistema.
2. **Regras heurísticas:** documente cada regra (ex.: modificação de boot sector, injeção em processos críticos) e aplique scoring para determinar ações (alerta, quarentena, limpeza).
3. **Sandbox seguro:** utilize ambientes controlados (WSL, VM leve, técnica de instrumentação) para analisar amostras suspeitas sem arriscar o host.
4. **Aprendizado contínuo:** reforce regras com dados anonimizados (taxa de falsos positivos) e rotinas manuais para classificar casos ambíguos.

# Atualizações e confiança
- Distribua assinaturas e heurísticas por canal HTTPS assinado digitalmente (certificado gerenciado) e verifique SHA-256 na aplicação.
- Suporte rollback automático caso uma atualização cause instabilidade.
- Registre decisões críticas (quarentena, limpeza) com timestamp UTC e IDs de processo/usuário.
- Proteja o serviço com políticas de integridade (ex.: serviço Windows protegido) para evitar encerramentos forçados.

# Testes e validação
- Monte um repertório de amostras limpas e maliciosas (EICAR, kits como CALDERA/FLARE) e automatize varreduras diárias em ambientes controlados.
- Crie pipelines de CI que executem testes de desempenho (tempo de scan por MB) e detecção regressiva.
- Simule falsos positivos e ajuste thresholds com métricas claras (precision/recall).
- Valide compatibilidade com recursos do Windows 11 (SmartScreen, UAC, mitigação de DEP/ASLR).

# Implantação e manutenção
- Empacote como MSI ou via Windows App Installer, garantindo instalação do serviço e interface.
- Use logging robusto (ETW para eventos críticos, arquivos rotacionados imunes à alteração) e dashboards simples (Power BI/Grafana).
- Publique o código em repositório open source com licença compatível (GPLv3 ou Apache 2.0) e explique a cadeia de confiança dos contribuidores.
- Monitore indicadores como latência de varredura, uso de CPU e eventos de kernel para detectar regressões.

# Checklist rápido
- [ ] Modularização clara entre kernel e espaço de usuário.
- [ ] Base de assinaturas versionada e atualizável.
- [ ] Regras heurísticas documentadas e testadas.
- [ ] Pipeline de atualização seguro com rollback.
- [ ] Telemetria e logs protegidos.
- [ ] Scripts/testes automáticos cobrindo detecção e desempenho.
- [ ] Instalação empacotada compatível com Windows 11.
- [ ] Licença aberta e documentação clara para colaboradores.
