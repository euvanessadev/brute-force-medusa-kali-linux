# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto desenvolvido como parte do bootcamp de Ethical Hacking da **DIO**, com o objetivo de simular, em ambiente controlado, um ataque de força bruta contra credenciais SMB utilizando o **Medusa** no **Kali Linux**, tendo como alvo a máquina intencionalmente vulnerável **Metasploitable 2**.

## 🎯 Objetivo

Compreender na prática como credenciais corporativas fracas podem ser exploradas por cibercriminosos, utilizando ferramentas clássicas de pentest para demonstrar a importância de políticas de senha robustas e autenticação multifator (MFA).

> ⚠️ **Aviso:** este laboratório foi executado exclusivamente em ambiente isolado e controlado (VMs próprias), com finalidade educacional. Técnicas de força bruta nunca devem ser aplicadas contra sistemas sem autorização explícita.

## 🧰 Ferramentas utilizadas

- **Kali Linux** — distribuição Linux voltada para testes de segurança
- **Metasploitable 2** — máquina virtual intencionalmente vulnerável, usada como alvo
- **Medusa** — ferramenta de brute force paralelo, usada no ataque ao serviço SMB
- **smbclient** — utilizado para validar o acesso obtido após a descoberta das credenciais

## 📂 Trilha de conteúdo do curso

Este projeto está baseado na seguinte sequência de aulas:

1. Introdução
2. Password Spraying e Credential Stuffing
3. Hydra no Kali Linux
4. Ncrack no Kali Linux
5. John no Kali Linux
6. WPScan no Kali Linux
7. Patator no Kali Linux
8. Ambiente com Kali Linux e Metasploitable 2
9. Alcançando a Máquina Vulnerável no Metasploitable 2
10. Criando Arquivos de Usuários e Senhas Comuns
11. Ataques de Força Bruta em Formulários de Login Web
12. Criação de Wordlists
13. Utilizando o Medusa para Simular Combinações de Acesso
14. Ataque em Cadeia: Enumeração SMB e Password Spraying
15. Simulando um Cenário Corporativo Mal Configurado
16. Criando uma Lista de Usuários
17. Testando o Acesso Utilizando Smbclient
18. Encerramento
19. Aula Extra: Limitações do Medusa e Dicas Finais
20. Entendendo o Desafio

## 🛠️ Etapas realizadas

1. **Preparação do ambiente**
   - Configuração da rede entre Kali Linux e Metasploitable 2 (modo bridge/host-only)
   - Verificação de conectividade e reconhecimento do host alvo

2. **Criação das wordlists**
   - Elaboração de uma wordlist de usuários comuns
   - Elaboração de uma wordlist de senhas fracas/comuns, simulando más práticas de segurança

3. **Execução do ataque de força bruta**
   - Uso do Medusa para testar combinações de usuário/senha contra o serviço SMB (porta 445) do Metasploitable 2
   - Execução de tentativas em paralelo para otimizar o tempo de ataque

4. **Validação do acesso**
   - Utilização do `smbclient` para confirmar o acesso com as credenciais obtidas
   - Verificação dos compartilhamentos e permissões disponíveis

5. **Análise crítica**
   - Discussão sobre falsos-positivos comuns em ataques de força bruta
   - Reflexão sobre as limitações dessas técnicas em interfaces web modernas
   - Avaliação da relevância contínua de ferramentas clássicas mesmo em um cenário de IA e MFA

## 📚 Principais aprendizados

- Senhas fracas e reutilizadas continuam sendo uma das principais portas de entrada para invasores
- Ferramentas de força bruta "tentativa e erro" ainda são extremamente eficazes contra serviços e sistemas mal configurados
- MFA e políticas de senha fortes são medidas de mitigação essenciais, mas não substituem auditorias periódicas de segurança
- A importância de testes de penetração controlados para identificar vulnerabilidades antes que sejam exploradas maliciosamente

## 🔒 Boas práticas de mitigação discutidas

- Implementação de MFA em todos os serviços críticos
- Políticas de bloqueio de conta após múltiplas tentativas falhas
- Monitoramento e alertas para tentativas repetidas de autenticação
- Desativação de serviços legados (como SMBv1) quando não forem estritamente necessários

## 📜 Licença e finalidade

Este repositório tem finalidade exclusivamente **educacional**, desenvolvido no contexto do bootcamp de Ethical Hacking da DIO (Digital Innovation One).

---

**Autor:** [seu nome aqui]
**Bootcamp:** Ethical Hacking — DIO
**Projeto:** Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux
