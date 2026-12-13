# Auditoria de autenticação e prevenção de força bruta

**Bootcamp Santander | DIO — Cibersegurança**  
**Autora:** NayVictoria • **Data:** 12/12/2026

## Objetivo

Construir um laboratório local para compreender riscos de autenticação fraca, credenciais padrão e exposição de serviços, usando Kali Linux, Medusa, Nmap, Metasploitable 2 e DVWA. A entrega segue a modalidade adaptada permitida pelo desafio: auditoria FTP automatizada, autenticação web manual e avaliação de exposição SMB, com estudo conceitual de password spraying.

> Escopo ético: todas as atividades descritas foram realizadas nas máquinas virtuais próprias, em rede Host-only. O Metasploitable é deliberadamente vulnerável e não deve ser conectado à internet ou a redes de produção.

## 1. Ambiente

| Máquina | IP | Configuração observada |
|---|---|---|
| Kali Linux 2026.3 | 192.168.56.101 | 2 GB RAM, 2 CPUs, disco virtual de 80,09 GB |
| Metasploitable 2 | 192.168.56.102 | Disco VMDK de 8 GB; Linux de 32 bits |

As máquinas foram configuradas no VirtualBox com o mesmo adaptador Host-only. Essa modalidade permite comunicação com o hospedeiro e entre as VMs, sem acesso externo por esse adaptador. A rede utilizada foi 192.168.56.0/24.

![Kali configurado](images/01-kali-configurado.webp)

![Rede do Kali](images/02-rede-kali.webp)

![Rede do Metasploitable](images/04-rede-metasploitable.webp)

## 2. Conectividade

O endereço do Metasploitable foi identificado com `ifconfig` e o do Kali com `ip a`. O comando `ping -c 4 192.168.56.102` retornou quatro respostas, nenhuma perda de pacote e latência média de 1,382 ms.

![IP do Metasploitable](images/05-ip-metasploitable.png)

![Teste de conectividade](images/06-conectividade.webp)

## 3. Identificação dos serviços

Foi realizada uma varredura de serviços com Nmap no endereço da VM de treinamento. O comando foi `nmap -sV -p 21,80,139,445 192.168.56.102`. A ferramenta Medusa foi localizada em `/usr/bin/medusa`.

| Porta TCP | Serviço | Versão identificada | Estado |
|---|---|---|---|
| 21 | FTP | vsftpd 2.3.4 | Aberta |
| 80 | HTTP | Apache 2.2.8 (Ubuntu) | Aberta |
| 139 | NetBIOS | Samba 3.x–4.x | Aberta |
| 445 | SMB | Samba 3.x–4.x | Aberta |

O aviso de resolução DNS não impediu a identificação dos serviços. Uma porta aberta, por si só, não comprova uma vulnerabilidade explorável.

![Varredura e confirmação do Medusa](images/07-nmap-medusa.webp)

## 4. Cenário FTP — auditoria automatizada

Foi criada uma lista pequena de quatro senhas de laboratório e usada a ferramenta Medusa v2.3 para avaliar a autenticação FTP de uma conta de treinamento. A primeira execução falhou por erro de digitação do endereço IP; após a correção, o teste retornou sucesso na quarta tentativa.

| Indicador | Resultado |
|---|---|
| Tentativas registradas | 4 |
| Tentativas sem sucesso | 3 |
| Credencial de laboratório aceita | 1 |
| Intervalo entre primeira tentativa e sucesso | Aproximadamente 6 segundos |

A credencial padrão aceita ilustra o risco de senhas previsíveis. O teste não comprova ausência de todos os mecanismos de bloqueio ou limitação de tentativas.

![Resultado da auditoria FTP](images/09-auditoria-ftp.webp)

## 5. Cenário web — DVWA

O DVWA v1.0.7 foi acessado pelo navegador do Kali. No módulo Brute Force, com nível de segurança High e PHPIDS desabilitado, foram realizadas duas tentativas manuais: uma incorreta e outra com a credencial padrão de treinamento. A primeira foi recusada e a segunda permitiu acesso à área protegida. Também foi observado o uso de HTTP sem TLS e a indicação de credenciais padrão na página inicial de login.

![Página de login](images/10-dvwa-login.webp)

![Autenticação negada](images/13-dvwa-falha.webp)

![Autenticação aceita](images/14-dvwa-sucesso.webp)

A automação de tentativas no formulário web não foi executada. O teste manual não permite concluir que inexista limitação de tentativas ou outras proteções no nível High.

## 6. Cenário SMB — exposição de compartilhamentos

Foi confirmada a presença do cliente `smbclient`. A consulta anônima `smbclient -L //192.168.56.102 -N` retornou `Anonymous login successful` e listou os compartilhamentos print$, tmp, opt, IPC$ e ADMIN$. O servidor foi identificado como Samba 3.0.20-Debian, no grupo WORKGROUP. A ferramenta também informou reconexão com SMB1 para listar o grupo de trabalho.

![Consulta SMB](images/16-smb-compartilhamentos.webp)

A listagem anônima evidencia exposição de nomes e informações dos compartilhamentos, mas não comprova acesso de leitura ou escrita aos arquivos. Não foi realizado password spraying nem enumeração de contas de usuário; esses conceitos foram abordados teoricamente.

## 7. Medidas de mitigação

| Risco observado ou estudado | Recomendação |
|---|---|
| Credenciais padrão e senhas fracas | Substituir credenciais iniciais, usar senhas únicas e bloquear senhas comuns |
| Tentativas repetidas de autenticação | Aplicar limitação de taxa, atrasos progressivos e monitoramento de falhas |
| FTP sem proteção de transporte | Migrar para SFTP ou outro protocolo seguro |
| HTTP sem TLS | Implantar HTTPS e proteger sessões e credenciais |
| Exposição anônima SMB | Desabilitar acesso de convidado quando desnecessário, revisar permissões e restringir portas à rede autorizada |
| SMB1 e versões antigas | Desabilitar protocolos legados quando possível e atualizar sistemas |
| Password spraying | Monitorar falhas distribuídas entre contas, adotar MFA quando suportado e políticas contra senhas comuns |

Essas medidas são recomendações; não foram implementadas nem retestadas neste laboratório.

## 8. Conclusão

O projeto permitiu praticar a configuração de máquinas virtuais, verificar conectividade, identificar serviços, observar uma auditoria de autenticação automatizada e comparar respostas de login web. A consulta SMB evidenciou a importância de restringir informações disponibilizadas sem autenticação. A experiência também reforçou a necessidade de delimitar o escopo dos testes, registrar falhas de execução e não confundir evidências observadas com riscos apenas hipotéticos.

- [Registro de evidências](docs/evidencias.md)
- [Conceitos e prevenção](docs/conceitos-e-prevencao.md)

## Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap](https://nmap.org/book/)
- [DVWA](https://github.com/digininja/DVWA)
- [GitHub Docs](https://docs.github.com/)
