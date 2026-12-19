# Trilha de Estudos em Cibersegurança

Repositório de estudos práticos em cibersegurança, organizado em uma
trilha progressiva que combina fundamentos, laboratório controlado,
auditoria autorizada e medidas defensivas.

## Objetivo

Desenvolver conhecimentos de segurança da informação por meio de
exercícios reproduzíveis em um ambiente virtual isolado, documentando
riscos, resultados e formas de mitigação.

## Conteúdo do repositório

-   `AGENT.MD` --- orientações completas da trilha, etapas de estudo,
    critérios de conclusão, regras de segurança e modelo de registro.
-   `READ.ME` --- apresentação do projeto e instruções iniciais.

## Laboratório sugerido

  -----------------------------------------------------------------------
  Componente                          Finalidade
  ----------------------------------- -----------------------------------
  VirtualBox                          Virtualização do ambiente

  Kali Linux                          Estação de análise e auditoria

  Metasploitable 2                    Máquina intencionalmente vulnerável
                                      para laboratório

  DVWA                                Aplicação web vulnerável para
                                      aprendizagem
  -----------------------------------------------------------------------

### Rede

Utilize uma rede **Host-only** entre as máquinas virtuais. Não exponha
Metasploitable 2 ou DVWA à Internet ou à rede pública. Faça snapshots
antes dos exercícios e mantenha contas e dados exclusivamente fictícios.

## Trilha resumida

1.  Fundamentos de informática e redes.
2.  Linux e linha de comando.
3.  Fundamentos de segurança da informação.
4.  Preparação e isolamento do laboratório.
5.  Reconhecimento e análise de serviços.
6.  Auditoria controlada de autenticação e senhas com Medusa.
7.  Segurança de aplicações web com DVWA.
8.  Programação e automação segura com Python.
9.  Defesa, monitoramento e resposta a incidentes.
10. Portfólio, relatório técnico e revisão.

Consulte `AGENT.MD` para o conteúdo detalhado, atividades práticas e
critérios de conclusão de cada etapa.

## Como começar

1.  Leia o arquivo `AGENT.MD`.
2.  Instale o VirtualBox e prepare as VMs indicadas.
3.  Configure a rede Host-only e valide a conectividade.
4.  Registre os endereços IP e crie snapshots.
5.  Avance uma etapa por vez, documentando comandos, resultados e
    correções.

## Regras de uso responsável

-   Execute testes somente em máquinas próprias ou com autorização
    explícita.
-   Use apenas contas, arquivos e dados fictícios.
-   Não utilize as técnicas deste repositório contra sistemas de
    terceiros.
-   Não exponha máquinas vulneráveis à Internet.
-   Priorize prevenção, detecção, correção e recuperação.
-   Não inclua senhas, tokens, endereços pessoais ou outras informações
    sensíveis nos relatórios.

## Estrutura sugerida

``` text
cybersecurity-study-roadmap/
├── AGENT.MD
├── READ.ME
├── docs/
│   ├── topologia-laboratorio.md
│   └── relatorios/
├── labs/
│   ├── redes/
│   ├── autenticacao/
│   ├── seguranca-web/
│   └── python/
└── evidencias/
```

## Registro dos laboratórios

Para cada atividade, registre: - Objetivo e escopo autorizado. -
Ambiente e ferramentas utilizadas. - Procedimento executado. - Resultado
observado e evidências. - Risco identificado. - Mitigação recomendada. -
Aprendizados e próximos passos.

## Aviso

Este repositório tem finalidade educacional. O uso de ferramentas de
auditoria deve respeitar a legislação aplicável e os limites de
autorização do ambiente de teste. O estudante é responsável por manter o
laboratório isolado e utilizar as ferramentas de forma ética.

------------------------------------------------------------------------

**Projeto:** Trilha prática de estudos em Cibersegurança\
**Nível:** Iniciante ao intermediário\
**Foco:** Fundamentos, laboratório seguro, auditoria autorizada e defesa
