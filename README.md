# simulando_ataque_medusa
Desafio DIO de simulação de um ataque de Brute Force, no Kali linux e a ferramenta Medusa em um ambiente vulneravel.

Ataque de força bruta: técnica utilizada para descobrir credenciais (usuário e senha) por meio de tentativas automáticas e sucessivas.

Medusa: ferramenta de força bruta rápida e modular utilizada para testar autenticações em diversos protocolos de rede.

Serviços analisados:

FTP (File Transfer Protocol): serviço de transferência de arquivos.
HTTP (Web Login): autenticação em páginas web.
SMB (Server Message Block): protocolo de compartilhamento de arquivos e impressoras em redes Windows.

 Procedimentos Realizados
-- Ambiente de Testes

Máquina virtual com Kali Linux (host do ataque).
Máquina alvo metasploitable 2.0.
Utilização de listas de usuários e senhas para fins educacionais que sçao comuns no sistema.

-- Testes Realizados

1. FTP
medusa -h 192.168.56.102 -u admin -P senhas.txt -M ftp
O comando acima realizou tentativas de login no serviço FTP da máquina alvo.
Após algumas tentativas, o Medusa conseguiu autenticar com as credenciais user: msfadmin pw: msfadmin

2. Web Login
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http -m PAGE: '/dvwa/login.php' -m FORM: 'username=^USER^&password=^PASS^&Login=Login' -m 'FAIL=Login Failed' -t 6
Teste de força bruta em um formulário de login simples.
Credencial válida foi encontrada, mostrando que o sistema não tinha um bloqueio após múltiplas tentativas.

3. SMB
medusa -h 192.168.0.10 -u guest -P senhas.txt -M smbnt
Teste de autenticação no serviço SMB.
Credenciais fracas foram identificadas, como admin:password.

-Resultados Obtidos
Serviço	Resultado	Vulnerabilidade Identificada
FTP	Login bem-sucedido com senha fraca.	(Falta de política de complexidade de senha)
Web Login com sucesso apos tentativas identificou login e senha validos.
SMB	Login com credenciais padrão.	(Senhas padrão não alteradas)


-- Medidas de Mitigação

Implementar políticas de senhas fortes (mínimo de 8 caracteres, incluindo letras, números e símbolos).
Habilitar bloqueio temporário de conta após várias tentativas falhas.
Desabilitar contas padrão e serviços desnecessários.
Utilizar autenticação multifator (MFA) sempre que possível.
Monitorar logs de autenticação para identificar tentativas suspeitas.

-- Conclusão

A atividade permitiu compreender na prática o funcionamento de ataques de força bruta e a importância de medidas preventivas em sistemas de autenticação.
Foi possível observar que credenciais simples ou padrão representam riscos significativos e podem ser facilmente comprometidas com ferramentas automatizadas como o Medusa.
Com base nos resultados, conclui-se que políticas de segurança adequadas e monitoramento contínuo são fundamentais para reduzir vulnerabilidades e fortalecer a segurança de sistemas e redes.
