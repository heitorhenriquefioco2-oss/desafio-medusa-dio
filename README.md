# Desafio de Segurança Cibernética - DIO

## Objetivo

-Configurar o ambiente: duas VMs (Kali Linux e Metasploitable 2) no VirtualBox, com rede interna (host-only).

-Executar ataques simulados: força bruta em FTP, automação de tentativas em formulário web (DVWA) e password spraying em SMB com enumeração de usuários.

-Documentar os testes: wordlists simples, comandos utilizados, validação de acessos e recomendações de mitigação.

 ## Ferramentas utilizadas
  Para a execução do desafio, fiz o uso apenas do enum4linux e nmap para a enumeração do ambiente, Medusa, Hydra, e o VirtualBox junto ao Kali e ao Metasploitable 2
  
## Criação do ambiente
 Para criar o ambiente na minha máquina, eu usei um kali linux rodando em uma máquina virtual (que por sinal tem uma versão pré configurada para este cenário muito útil) junto a uma outra instância rodando um ambiente metasploitable. Para que todos os testes possam ser devidamente realizados me certifiquei de usar a mesma rede nas duas instâncias que no caso do virtualbox é só manter a opção "Host-only adapter" em ambas as instâncias.
 Como essa parte é apenas a configuração do ambiente, não vou me aprofundar muito, apenas deixar algumas das partes que eu considero essenciais para a execução em ambas as instâncias.
[Capturas de tela do ambiente](images/ambiente/)

 ## Enumeração
  Após obter o ip do ambiente alvo com um simples "ifconfig", utilizei o enum4linux para enumeração dos usuários no ambiente e a título de curiosidade, registrei todo o resultado no arquivo [saida_enumeração.txt](resultados/saida_enumeração.txt)
  
  O comando para enumeração neste caso foi:
  
	enum4linux -a 192.168.56.101 | tee saida_enumeração.txt

  Para identificar que dentro do ambiente temos os serviços SSH(porta 22), FTP (porta 21), uma página WEB(porta 80) que no nosso caso, está rodando o DVWA e o Samba (portas 139 e 445) fiz o uso do nmap e novamente, a título de curiosidade registrei a saida no arquivo [saida_enumeração_serviços.txt](resultados/saida_enumeração_serviços.txt)
  
  O comando para enumeração neste caso foi:   
  
  	nmap -sV -p 21,22,80,139,445 192.168.56.101 | tee saida_enumeração_serviços.txt

  
  ## Wordlists
Como esse é um ambiente controlado, criei apenas 2 wordlists com usuários e senhas que eventualmente vão ter a autenticação aprovada em todos os testes. Arquivos: [Usuários](wordlists/usuarios.txt) e [Senhas](wordlists/senhas.txt)
  
  ## Bruteforce FTP
   Com todas essas informações coletadas, finalmente dei continuidade ao ataque e como de costume, registrei todo o resultado no arquivo [resultado_ftp](resultados/resultado_ftp.txt).
   
O comando utilizado foi:

	medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -t 6 | tee resultado_ftp.txt
   
Como podemos observar, neste caso o user é msfadmin e a senha msfadmin
   
   ## Bruteforce DVWA
   Nesse caso específico, eu consegui encontrar uma maneira um pouco mais limpa e eficiente do que usar o método HTTP que é utilizando o HTTP-POST. O resultado foi registrado em [resultado_dvwa](resultados/resulltado_dvwa.txt).
   
   O comando utilizado foi:

	hydra -L usuarios.txt -P senhas.txt 192.168.56.101 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed" | tee resultado_dvwa.txt

   
   Como podemos observar, neste caso o user é admin e a senha password
   
   
   ## Bruteforce SMB utilizando Password Spraying
   
   E por fim, temos o SMB. Como a enumeração de usuários já foi feita anteriormente, nesse caso eu apenas parti para a parte divertida registrando o resultado no arquivo [resultado_smb](resultados/resultado_sfmb.txt).
    
O comando utilizado foi:
	
	medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M smbnt -t 2 -T 50 | tee resultado_smb.txt
	
Como podemos observar, neste caso o user é msfadmin e a senha msfadmin

 ## Recomendações

Há várias maneiras de se proteger desse tipo de ataque. Como desenvolvedor eu me certificaria de estar todos os serviços atualizados e com a necessidade de alguma interação humana para completar o login, como por exemplo, um CAPTCHA junto a senhas que eventualmente expiram.

Quanto ao usuário, creio que as melhores recomendações sejam sempre optar pela autenticação de dois fatores e utilizar senhas complexas e com padrões imprevisiveis para cada serviço, visto que constantemente temos bancos de dados vazados na internet (gosto de utilizar o site haveibeenpwned.com para esse tipo de consulta)

 ## Finalização

A realização deste desafio permitiu consolidar meus conhecimentos sobre enumeração de serviços, auditoria de autenticação e identificação de vulnerabilidades principalmente relacionadas ao uso de credenciais fracas ou previsíveis.
	
Como mencionado anteriormente, é de extrema importância reforçar que esse teste foi feito em um ambiente controlado e propositalmente vulnerável.
