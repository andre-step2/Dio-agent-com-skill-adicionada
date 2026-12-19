Trilha de Estudos em Cibersegurança
Objetivo
Este documento orienta um agente de estudos (ou estudante) na construção
de uma trilha prática e progressiva em cibersegurança, com foco em
fundamentos, segurança defensiva, testes autorizados e documentação de
laboratório.

A trilha utiliza ferramentas como Kali Linux, VirtualBox, Metasploitable
2 e DVWA em uma rede isolada. Todo teste deve ocorrer somente em
sistemas próprios ou com autorização explícita.
Princípios de trabalho
1. Legalidade e ética: não testar sistemas de terceiros sem
   autorização formal.
2. Isolamento: manter máquinas vulneráveis em rede Host-only ou em
   outra rede de laboratório sem exposição à Internet.
3. Segurança: usar snapshots antes dos testes e restaurar o
   ambiente após atividades que possam alterá-lo.
4. Aprendizado: compreender o conceito antes de executar uma
   ferramenta.
5. Evidências: registrar comandos, resultados, capturas de tela,
   limitações e conclusões.
6. Defesa: para cada técnica ofensiva estudada, identificar formas
   de prevenção, detecção e resposta.
Trilha de estudos
Etapa 1 --- Fundamentos de informática e redes
Estudar - Sistemas operacionais, processos, permissões, arquivos e
serviços. - Modelo TCP/IP e noções do modelo OSI. - Endereçamento IPv4,
máscara, gateway, DNS, DHCP, portas e protocolos. - HTTP/HTTPS, SSH, FTP
e conceitos de autenticação.

Praticar - Usar ip a, ip route, ping, ss -tuln e
traceroute. - Identificar o endereço IP das VMs e validar a
comunicação entre elas. - Desenhar a topologia do laboratório.

Critério de conclusão: explicar como as máquinas se comunicam e
identificar serviços e portas em um ambiente próprio.
Etapa 2 --- Linux e linha de comando
Estudar - Estrutura de diretórios, usuários, grupos e permissões. -
Gerenciamento de pacotes, processos, serviços e logs. - Shell,
redirecionamento, pipes e scripts básicos.

Praticar - Criar usuários e ajustar permissões em arquivos de
teste. - Consultar logs e estado de serviços. - Automatizar tarefas
simples com Bash.

Critério de conclusão: administrar tarefas básicas no Kali Linux e
interpretar logs comuns.
Etapa 3 --- Fundamentos de segurança
Estudar - Confidencialidade, integridade e disponibilidade. -
Autenticação, autorização, MFA e princípio do menor privilégio. -
Criptografia, hashing, backups, gestão de vulnerabilidades. - Engenharia
social, phishing e segurança de senhas.

Praticar - Comparar hashes de arquivos de teste. - Criar uma
política de senhas e discutir seus limites. - Elaborar uma lista de
controles preventivos.

Critério de conclusão: relacionar ameaças, vulnerabilidades,
impactos e controles.
Etapa 4 --- Preparação do laboratório
Ambiente sugerido - VirtualBox. - Kali Linux como estação de
análise. - Metasploitable 2 como alvo intencionalmente vulnerável. -
DVWA para exercícios de segurança em aplicações web.

Configuração - Criar uma rede Host-only para as VMs. - Confirmar que
as máquinas estão na mesma rede isolada. - Evitar modo Bridge para
máquinas vulneráveis. - Registrar IPs, configurações e snapshots.

Validação - Testar conectividade com ping. - Verificar endereços
com ip a. - Confirmar que serviços vulneráveis não estão expostos à
rede doméstica ou pública.

Critério de conclusão: demonstrar a topologia e comprovar o
isolamento do laboratório.
Etapa 5 --- Reconhecimento e análise de serviços
Estudar - Descoberta de hosts e enumeração de serviços. - Diferença
entre porta aberta, fechada e filtrada. - Identificação de versões e
riscos de serviços desnecessários.

Praticar - Fazer inventário dos serviços da VM vulnerável. -
Utilizar ferramentas de diagnóstico e varredura somente no
laboratório. - Comparar os resultados com a configuração esperada.

Critério de conclusão: produzir um inventário com serviço, porta,
observação e recomendação defensiva.
Etapa 6 --- Autenticação e auditoria de senhas
Estudar - Ataques de tentativa repetida e riscos de credenciais
fracas. - Bloqueio progressivo, limitação de taxa, MFA e
monitoramento. - Armazenamento seguro de senhas e hashes.

Praticar - Usar Medusa apenas contra um serviço de laboratório
expressamente autorizado. - Usar contas de teste e listas pequenas,
criadas para o exercício. - Registrar tentativas, duração e resposta do
serviço. - Repetir a avaliação após aplicar controles defensivos, quando
possível.

Critério de conclusão: explicar o risco observado e recomendar
controles como MFA, rate limiting, política de senhas e alertas.
Etapa 7 --- Segurança de aplicações web
Estudar - Requisições HTTP, sessões, cookies e controle de acesso. -
Principais classes de falhas web, incluindo injeção e XSS. - Validação
de entrada, codificação de saída e consultas parametrizadas.

Praticar - Utilizar DVWA em ambiente local e isolado. - Começar por
níveis de dificuldade baixos e compreender o comportamento. - Documentar
a falha, o impacto e a correção. - Verificar se a correção impede a
repetição do teste.

Critério de conclusão: documentar pelo menos uma falha web de
laboratório e sua mitigação.
Etapa 8 --- Programação e automação segura
Estudar - Python, variáveis, funções, arquivos, exceções e
bibliotecas. - Scripts para inventário, análise de logs e validação de
configurações. - Princípios de desenvolvimento seguro.

Praticar - Criar um analisador simples de logs. - Calcular hashes de
arquivos para verificar integridade. - Criar uma simulação didática de
ransomware que opere somente em uma pasta temporária com arquivos
fictícios, sem persistência, propagação ou execução automática. - Criar
uma demonstração de registro de teclas digitadas manualmente em um campo
de teste, sem captura global, ocultação ou envio de dados.

Critério de conclusão: entregar scripts com escopo limitado,
comentários, instruções de execução e medidas de segurança.
Etapa 9 --- Defesa, monitoramento e resposta
Estudar - Logs de autenticação e sistema. - Indicadores de
comprometimento. - Hardening, atualização, firewall e backups. - Noções
de resposta a incidentes.

Praticar - Identificar eventos de login em logs de laboratório. -
Criar regras simples de alerta para eventos repetidos. - Aplicar
atualizações e desativar serviços desnecessários em uma VM de teste. -
Elaborar um pequeno plano de resposta a incidente.

Critério de conclusão: apresentar evidências de detecção e um plano
de contenção, erradicação e recuperação.
Etapa 10 --- Portfólio e revisão
Para cada projeto, incluir: - Objetivo e escopo autorizado. - Diagrama
do laboratório. - Ferramentas e versões utilizadas. - Procedimento
reproduzível. - Evidências sem dados pessoais ou credenciais reais. -
Resultados e limitações. - Riscos identificados e recomendações. -
Referências consultadas.

Projeto final sugerido: auditoria controlada do ambiente
Metasploitable 2 e de uma aplicação DVWA, com relatório técnico e plano
de mitigação.
Rotina sugerida
Uma rotina sustentável pode ser organizada em 5 a 7 horas semanais: - 2
horas de teoria. - 2 a 3 horas de laboratório. - 1 hora de
documentação. - 1 hora de revisão e exercícios.

A duração de cada etapa deve depender do domínio demonstrado, não apenas
do tempo decorrido.
Modelo de registro de atividade
- Data:
- Etapa:
- Objetivo:
- Ambiente e IPs de laboratório:
- Ferramentas e versões:
- Procedimento:
- Resultado observado:
- Evidências:
- Risco identificado:
- Mitigação recomendada:
- O que aprendi / próximos passos:
Regras para o agente de estudos
Ao orientar o estudante: - Explique primeiro o conceito e depois a
prática. - Forneça comandos com contexto e escopo claramente
delimitado. - Nunca oriente testes contra alvos públicos ou não
autorizados. - Não proponha furtividade, persistência, evasão ou coleta
de dados de terceiros. - Prefira demonstrações benignas e reversíveis. -
Ajude a interpretar resultados sem inventar evidências. - Incentive
documentação clara e recomendações defensivas.