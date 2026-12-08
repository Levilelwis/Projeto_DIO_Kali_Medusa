# Registro de resultados e evidências

## Resultados preservados
- Ping Kali -> Metasploitable: 4 enviados, 4 recebidos, 0% perda.
- FTP: porta 21 aberta; conexão manual estabelecida; diretório `vulnerable` acessado.
- Serviços identificados: vsftpd 2.3.4; OpenSSH 4.7p1; Apache 2.2.8/PHP 5.2.4; DVWA 1.0.7.
- DVWA: nível Low; formulário GET com campos `username` e `password`; observadas mensagens de sucesso e falha.
- Medusa FTP: histórico registra teste direcionado com indicação de conta encontrada, mas não preserva a saída completa nem credenciais exatas.
- SMB: ajuda do módulo `smbnt` consultada; saída completa de enumeração/spraying não preservada.

## Adicionar capturas originais
Coloque imagens/logs autênticos em `images/` ou `relatorios/`. Não edite capturas para simular resultados. Inclua data, comando e contexto em cada legenda.
