# Oi, eu sou o Felipe 👋

Estudante de Cibersegurança na Unimar (Marília/SP) e moro em Tupã. O que mais gosto é da parte defensiva: monitorar, ler log e entender o que aconteceu num ataque. Também trabalho como desenvolvedor autônomo, então acabo vendo segurança dos dois lados, de quem constrói e de quem defende.

Procurando estágio em segurança (SOC, Blue Team) ou em TI no geral. Remoto ou presencial em Tupã e Marília.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Felipe%20De%20Lyra-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/felipe-de-lyra-4855713b0)
[![Email](https://img.shields.io/badge/felipedelyra@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:felipedelyra@gmail.com)

## Projetos

### 🔑 [Keyhound](https://github.com/felipedelyra-arch/keyhound)
CLI em Python, publicada no [PyPI](https://pypi.org/project/keyhound), que procura senha, token e chave de API esquecidos no código e no histórico do Git. São 19 regras, 9 delas pra serviços brasileiros como Mercado Pago, Pix, Asaas e Supabase. Roda como hook de pre-commit e no GitHub Actions, e gera relatório SARIF.

```bash
pip install keyhound
```

### 🛡️ LabSOC
Laboratório numa VM com Kali pra simular um incidente do começo ao fim. Subi um SSH exposto, ataquei com força bruta, acompanhei as tentativas no Wireshark, achei a origem nos logs de autenticação e bloqueei o IP com Fail2ban. Depois mapeei no MITRE ATT&CK (T1110.001) e documentei detecção, triagem, resposta e mitigação.

### 🎮 [ACK-ADMY](https://github.com/felipedelyra-arch/Shield-ACK)
App gamificado pra ensinar cibersegurança, feito em Flutter, Firebase e Riverpod. O app nunca grava XP, progresso ou ranking direto: tudo passa por Cloud Functions em TypeScript, e as regras do Firestore bloqueiam escrita do cliente, com teste automatizado provando cada bloqueio. Assim ninguém trapaceia mexendo no app.

### 🐶 [Mercadog](https://github.com/felipedelyra-arch/mercadog1)
Site de petshop com loja, agendamento e painel da equipe. As regras de acesso ficam no banco (Supabase com RLS) e o preço do pedido é relido no servidor, então ninguém muda valor pelo navegador. React, PostgreSQL e Vercel. [Ver no ar](https://mercadog-inky.vercel.app)

## O que eu uso

**Segurança:** Wireshark, Fail2ban, Kali Linux, Wazuh, MITRE ATT&CK, OWASP Top 10, análise de logs e triagem de alertas  
**Infra:** Linux (Debian e Kali), SSH, redes TCP/IP, Docker básico  
**Dev:** Python, JavaScript, TypeScript, React, Next.js, Flutter/Dart, Firebase, Supabase/PostgreSQL, PHP/MySQL, Git, GitHub Actions, pytest

## Estudando agora

- Wazuh na Prática: fundamentos de SIEM e SOC (Udemy)
- SecureFlag, desenvolvimento seguro (pela faculdade)

Já concluí o Introduction to Cybersecurity da Cisco e o minicurso Upside Down Security da Shield-ACK.
