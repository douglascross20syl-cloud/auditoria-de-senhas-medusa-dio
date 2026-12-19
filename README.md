Auditoria de Senhas e Prevenção contra Ataques Brute Force

Projeto desenvolvido para o desafio da DIO

1. Introdução

Este projeto tem como objetivo estudar e documentar ataques de força bruta (Brute Force), Password Spraying e técnicas de autenticação utilizadas em serviços FTP, SMB e aplicações Web.

A proposta é compreender como essas vulnerabilidades podem ser exploradas em ambientes controlados e identificar medidas de segurança capazes de prevenir acessos não autorizados.

Devido às limitações de hardware disponíveis para executar máquinas virtuais, o projeto foi adaptado para uma abordagem de estudo técnico, análise de cenários e documentação.

2. Objetivos

- Compreender o funcionamento de ataques Brute Force.
- Conhecer a ferramenta Medusa e suas funcionalidades.
- Estudar vulnerabilidades relacionadas à autenticação.
- Analisar riscos em serviços FTP, SMB e aplicações Web.
- Conhecer técnicas de prevenção contra ataques de senha.
- Desenvolver documentação técnica utilizando Markdown.
- Compartilhar o conhecimento adquirido por meio do GitHub.

3. Ferramentas e tecnologias estudadas

Ferramenta| Finalidade
Kali Linux| Distribuição Linux voltada à segurança da informação.
Medusa| Ferramenta de auditoria de autenticação.
VirtualBox| Software de virtualização.
Metasploitable 2| Sistema intencionalmente vulnerável para laboratórios.
DVWA| Aplicação Web vulnerável para estudos de segurança.
Nmap| Ferramenta de descoberta e análise de serviços de rede.
GitHub| Hospedagem e compartilhamento da documentação.

4. Entendendo os ataques

4.1 Brute Force

O ataque de força bruta consiste em realizar diversas tentativas de autenticação utilizando combinações de usuários e senhas até encontrar uma combinação válida.

Principais riscos:

- Descoberta de senhas fracas.
- Acesso não autorizado.
- Comprometimento de contas.
- Exposição de informações.

4.2 Password Spraying

Password Spraying é uma técnica na qual uma ou poucas senhas comuns são testadas contra diferentes contas de usuários.

Diferentemente do Brute Force tradicional, o objetivo é evitar muitas tentativas consecutivas contra uma única conta.

Medidas de proteção:

- Utilização de senhas fortes.
- Autenticação multifator (MFA).
- Monitoramento de tentativas de login.
- Políticas de bloqueio e limitação de tentativas.

5. Conhecendo a ferramenta Medusa

O Medusa é uma ferramenta de auditoria de autenticação que permite avaliar a resistência de mecanismos de login em serviços compatíveis.

Entre os protocolos e serviços suportados estão:

- FTP.
- SMB.
- SSH.
- HTTP.

A ferramenta pode ser utilizada por profissionais de segurança para identificar problemas relacionados à autenticação, sempre com autorização do responsável pelo ambiente.

Exemplo de consulta à ajuda da ferramenta:

medusa -h

Esse comando apresenta informações de utilização e opções disponíveis.

Exemplo de consulta aos módulos:

medusa -d

Os comandos acima são referências de estudo e não representam resultados de ataques executados neste projeto.

6. Análise dos cenários

6.1 Serviço FTP

O FTP é um protocolo utilizado para transferência de arquivos entre computadores.

Um serviço FTP com autenticação fraca pode permitir acessos indevidos.

Riscos identificados:

- Senhas fracas.
- Credenciais reutilizadas.
- Ausência de monitoramento.
- Falta de proteção adequada na transmissão de credenciais.

Recomendações:

- Preferir SFTP ou FTPS.
- Utilizar senhas fortes.
- Restringir acessos.
- Monitorar tentativas de autenticação.

6.2 Aplicação Web — DVWA

O DVWA é uma aplicação intencionalmente vulnerável, utilizada para estudar falhas de segurança em aplicações Web.

Um dos cenários estudados é a tentativa automatizada de autenticação em formulários de login.

Riscos identificados:

- Ausência de limitação de tentativas.
- Senhas previsíveis.
- Falta de autenticação multifator.
- Mensagens de erro que revelam informações desnecessárias.

Recomendações:

- Implementar limitação de tentativas.
- Utilizar CAPTCHA quando apropriado.
- Implementar MFA.
- Registrar eventos de autenticação.
- Proteger o armazenamento de senhas com algoritmos adequados de hash e salt.

6.3 Serviço SMB

O SMB é um protocolo utilizado para compartilhamento de arquivos e recursos em redes.

A exposição indevida desse serviço pode representar riscos à segurança da organização.

Riscos identificados:

- Contas com senhas fracas.
- Permissões excessivas.
- Compartilhamentos expostos.
- Serviços desatualizados.
- Ausência de monitoramento.

Recomendações:

- Restringir o acesso ao serviço.
- Desabilitar versões inseguras do protocolo.
- Utilizar senhas fortes.
- Revisar permissões de usuários.
- Monitorar tentativas de autenticação.

7. Wordlists

Wordlists são listas de palavras utilizadas em testes de segurança para avaliar a resistência de senhas.

Exemplo de wordlist fictícia para documentação:

SenhaTeste01!
Laboratorio2026!
UsuarioDemo2026!
TesteSeguro123!

As palavras acima são exemplos didáticos e não devem ser utilizadas como senhas reais.

8. Registro dos testes e limitações

O projeto foi adaptado devido às limitações de hardware para execução de máquinas virtuais.

Por esse motivo, os cenários FTP, DVWA e SMB foram estudados e documentados conceitualmente, sem afirmar que os ataques foram executados ou que houve validação de credenciais.

Cenário| Situação
Estudo do Brute Force| Documentado
Estudo do Medusa| Documentado
FTP| Análise conceitual
DVWA| Análise conceitual
SMB| Análise conceitual
Wordlist| Exemplo didático
Mitigações| Documentadas

9. Medidas gerais de prevenção

Para reduzir os riscos de ataques contra mecanismos de autenticação, recomenda-se:

1. Utilizar senhas longas e exclusivas.
2. Implementar autenticação multifator.
3. Monitorar tentativas de autenticação.
4. Aplicar limitação de tentativas de login.
5. Bloquear ou investigar comportamentos suspeitos.
6. Manter sistemas atualizados.
7. Aplicar o princípio do menor privilégio.
8. Realizar auditorias periódicas.

10. Conclusão

O desenvolvimento deste projeto proporcionou o estudo de diferentes técnicas relacionadas à segurança de autenticação.

Foi possível compreender os conceitos de Brute Force, Password Spraying e os riscos associados aos serviços FTP, SMB e aplicações Web.

Também foi possível conhecer a finalidade da ferramenta Medusa e identificar medidas de prevenção que podem ser aplicadas em ambientes corporativos.

A experiência reforçou a importância de senhas fortes, monitoramento de eventos, autenticação multifator e políticas adequadas de controle de acesso.

A segurança da informação não depende apenas de identificar vulnerabilidades, mas também de compreender seus riscos e implementar medidas preventivas.

11. Referências

- Kali Linux: https://www.kali.org/
- Medusa: https://github.com/jmk-foofus/medusa
- DVWA: https://github.com/digininja/DVWA
- Metasploitable 2: https://docs.rapid7.com/metasploit/metasploitable-2/
- Nmap: https://nmap.org/
- GitHub Docs: https://docs.github.com/
- Markdown: https://www.markdownguide.org/

---

Projeto desenvolvido como atividade prática de aprendizagem em Cibersegurança — DIO.
