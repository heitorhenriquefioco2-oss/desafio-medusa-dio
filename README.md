# Desafio de Segurança Cibernética - DIO

## Objetivo
- Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB);
- Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado;
- Documentar processos técnicos de forma clara e estruturada;
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação;
- Utilizar o GitHub como portfólio técnico para compartilhar documentação e evidências.


## Criação do ambiente
 Para criar o ambiente na minha máquina, eu usei um kali linux rodando em uma máquina virtual (que por sinal tem uma versão pré configurada para este cenário muito útil) junto a uma outra instância rodando um ambiente metasploitable. Para que todos os testes possam ser devidamente realizados me certifiquei de usar a mesma rede nas duas instâncias que no caso do virtualbox é só manter a opção "Host-only adapter" em ambas as instâncias.
 Como essa parte é apenas a configuração do ambiente, não vou me aprofundar muito, apenas deixar algumas das partes que eu considero essenciais para a execução em ambas as instâncias.
[Capturas de tela do ambiente](images/ambiente/)
 
 ## Ferramentas utilizadas
  Para a execução do desafio, fiz o uso apenas do enum4linux e nmap para a enumeração do ambiente, Medusa, Hydra, e o VirtualBox junto ao Kali e ao Metasploitable 2
  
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
   Com todas essas informações coletadas, finalmente podemos dei continuidade ao ataque e como de costume, registrei todo o resultado no arquivo [resultado_ftp](resultados/resultado_ftp.txt).
   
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
	
 ## Finalização
	A realização deste desafio permitiu consolidar meus conhecimentos sobre enumeração de serviços, auditoria de autenticação e identificação de vulnerabilidades principalmente relacionadas ao uso de credenciais fracas ou previsíveis.
	
	Como mencionado anteriormente, é de extrema importância adicionar que esse teste foi feito em um ambiente controlado e propositalmente vulnerável.