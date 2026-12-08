# Projeto DIO — Testes controlados com Kali Linux, Medusa e Metasploitable 2

## 1. Objetivo

Documentar um laboratório didático e isolado de segurança da informação, utilizando Kali Linux como máquina de testes e Metasploitable 2 como alvo intencionalmente vulnerável. O escopo estudado inclui FTP, aplicação web DVWA e SMB/Samba, com foco em identificação de serviços, autenticação controlada e mitigação.

> **Uso autorizado:** este material destina-se exclusivamente ao laboratório local/isolado. Não execute testes de autenticação contra sistemas de terceiros.

## 2. Ambiente

| Componente | Configuração registrada |
|---|---|
| Máquina de testes | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Virtualização | Oracle VirtualBox |
| Rede do laboratório | `192.168.77.0/24` (rede interna isolada) |
| IP esperado do Kali | `192.168.77.10` |
| IP do Metasploitable 2 | `192.168.77.20` |
| Ferramenta de teste | Medusa |
| Aplicação web | DVWA |

Confirme os endereços após iniciar as VMs. O endereço `.20` pertence ao Metasploitable; não o configure na interface do Kali.

## 3. Preparação e validação da rede

No Kali:

```bash
ip -4 addr show
```
**Finalidade:** conferir o endereço IPv4 da interface de rede do Kali. O endereço esperado no laboratório é `192.168.77.10/24`.

```bash
ping -c 4 192.168.77.20
```
**Resultado registrado:** 4 pacotes transmitidos, 4 recebidos, 0% de perda. Isso confirmou conectividade entre as máquinas naquele momento.

Se a comunicação não funcionar após reiniciar as VMs, primeiro confira os endereços nas duas máquinas e a configuração de rede do VirtualBox. Não atribua `192.168.77.20` ao Kali.

## 4. Identificação dos serviços

No Kali:

```bash
nmap -sV -p 21 192.168.77.20
nmap -sV -p 22 192.168.77.20
nmap -sV -p 80 192.168.77.20
```

**Finalidade:** identificar versões dos serviços FTP, SSH e HTTP expostos pelo alvo.

**Resultados observados no laboratório:**
- FTP: `vsftpd 2.3.4`.
- SSH: `OpenSSH 4.7p1 Debian 8ubuntu1`.
- HTTP: `Apache 2.2.8 (Ubuntu)`, PHP `5.2.4`; DVWA `1.0.7` foi identificada na aplicação.

## 5. FTP — validação manual e Medusa

Teste de disponibilidade:

```bash
nc -vz 192.168.77.20 21
```
**Resultado registrado:** porta 21 aberta.

Conexão manual:

```bash
ftp 192.168.77.20
```
**Resultados registrados:** conexão estabelecida; acesso ao diretório `/home/msfadmin/vulnerable`; listagem observada com diretórios/itens como `mysql-ssl`, `samba`, `tikiwiki` e `twiki20030201`.

O histórico do laboratório também registra um teste direcionado do Medusa para FTP que retornou indicação de conta encontrada. A saída integral e a combinação exata de credenciais não estão preservadas neste pacote; por isso, não são reproduzidas nem presumidas.

Exemplo de sintaxe utilizada no exercício com listas locais:

```bash
medusa -h 192.168.77.20 -U usuarios.txt -P senhas.txt -M ftp
```

**Parâmetros:** `-h` define o alvo; `-U` indica a lista de usuários; `-P` indica a lista de senhas; `-M ftp` seleciona o módulo FTP. Execute somente contra o alvo autorizado do laboratório.

## 6. DVWA — formulário web

Foi acessada a aplicação DVWA no Metasploitable 2. O nível de segurança foi alterado para **Low** para fins didáticos. A página Brute Force foi aberta e o formulário foi inspecionado.

**Campos observados no HTML:**
- Método: `GET`.
- Campo de usuário: `username`.
- Campo de senha: `password`.
- Botão: `Login`.

**Mensagens observadas durante os testes manuais:**
- `Welcome to the password protected area`
- `Username and/or password incorrect.`

Essas mensagens demonstram que foram exercitados os caminhos de resposta de sucesso e falha do formulário. O registro disponível não preserva uma execução completa do módulo `web-form` do Medusa com a linha de comando e a saída final; portanto, este README não afirma que essa execução automatizada foi concluída com sucesso.

## 7. SMB/Samba

O serviço Samba/SMB foi incluído no escopo do laboratório. O histórico registra consulta à ajuda/opções do módulo `smbnt` do Medusa:

```bash
medusa -M smbnt -q
```

**Finalidade:** consultar as opções do módulo SMBNT do Medusa.

A evidência textual disponível não contém a saída integral de enumeração de usuários/compartilhamentos nem um resultado final de password spraying via Medusa. Assim, esses resultados não são declarados como comprovados neste relatório. Caso existam capturas de tela ou logs locais, adicione-os em `images/` ou `relatorios/` e atualize esta seção com os resultados exatos.

## 8. Listas de teste

As listas incluídas são pequenas listas didáticas, sem dados pessoais. Ajuste-as apenas para contas de teste criadas no laboratório.

- `wordlists/usuarios.txt`
- `wordlists/senhas.txt`

## 9. Medidas de mitigação

### FTP
- Desativar FTP sem criptografia quando não for necessário.
- Preferir SFTP ou FTPS com configuração segura.
- Desabilitar login anônimo e limitar contas com acesso.
- Aplicar senhas fortes, monitoramento e bloqueio/rate limit de tentativas.

### Aplicações web
- Implementar limitação de tentativas e atrasos progressivos.
- Usar MFA quando possível.
- Aplicar proteção contra CSRF, validação adequada e mensagens de erro que não revelem detalhes.
- Manter framework, servidor e aplicação atualizados.
- Não manter DVWA ou aplicações vulneráveis expostas à internet.

### SMB
- Desabilitar SMBv1 e protocolos legados.
- Restringir SMB por firewall e segmentação de rede.
- Usar senhas fortes, privilégios mínimos e auditoria de autenticação.
- Desabilitar contas e compartilhamentos desnecessários.

## 10. Conclusão e limites das evidências

O laboratório confirmou conectividade entre Kali e Metasploitable 2, identificou serviços FTP/SSH/HTTP, validou o acesso manual ao FTP e exercitou respostas de sucesso e falha na página Brute Force da DVWA. O estudo do módulo SMBNT do Medusa também foi iniciado.

**Limite documental:** não há, no registro atualmente preservado, saídas completas que comprovem uma execução automatizada final do Medusa para DVWA/web-form e SMB/password spraying. Esses pontos são identificados com transparência, sem inventar credenciais, saídas ou resultados. Se o aluno tiver os logs/capturas originais, pode anexá-los para completar a evidência.

## 11. Estrutura do repositório

```text
Projeto_DIO_Kali_Medusa/
├── README.md
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
├── scripts/
│   └── comandos-laboratorio.txt
├── images/
│   └── (adicione aqui suas capturas de tela)
└── relatorios/
    └── resultados-e-evidencias.md
```

## 12. Entrega DIO

Depois de publicar este projeto em um repositório GitHub público, envie o endereço do repositório no campo de entrega da plataforma DIO, junto com uma breve descrição do ambiente e dos testes documentados.
