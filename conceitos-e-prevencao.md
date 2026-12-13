# Conceitos e prevenção

- **Força bruta:** tentativa de descobrir uma credencial por sucessivas combinações. Uma auditoria com dicionário utiliza uma lista finita de candidatos; o teste FTP foi uma demonstração com quatro entradas.
- **Password spraying:** tentativa de uma ou poucas senhas comuns em várias contas. Foi estudado conceitualmente, sem execução neste projeto.
- **Credential stuffing:** uso de pares de credenciais previamente expostos; não foi testado.
- **Autenticação web:** foram comparadas uma resposta de falha e uma de sucesso. Não foi feita automação de formulário.
- **SMB:** a listagem anônima revelou nomes de recursos, não permissões efetivas de leitura ou escrita.

## Prevenção e validação futura

Substituir senhas padrão, aplicar limitação de tentativas e monitorar falhas, especialmente padrões distribuídos entre contas. Utilizar MFA quando suportado, TLS em aplicações web, protocolos seguros para arquivos e permissões mínimas. Desabilitar acessos anônimos e protocolos legados desnecessários. Uma avaliação posterior pode verificar a aplicação dessas medidas por meio de testes autorizados e análise de logs, sem assumir que foram implementadas neste trabalho.
