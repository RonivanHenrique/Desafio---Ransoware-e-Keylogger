# Desafio - Ransoware e Keylogger
Implementar, documentar e compartilhar um projeto prático para criptografia de dados e captura de teclas.
Malware e Keylogger com Python

Malware
Preparando o ambiente:

Foi criado uma pasta com o nome Malware, onde nela foram inseridos os arquivos a serem criptografados. Após a criação da pasta com os arquivos foi gerado um script em Python para gerar a chave de criptografia, salvar ela no computador e após efetuar a criptografia dos arquivos.
Neste script também foi inserido a mensagem para o usuário com as informações para pagamento do "resgate do dados" e envio do comprovante de pagamento para devolução dos arquivos.
Também foi criado o script que lê chave correta e faz a descriptografia dos arquivos.

keylogger
Preparando o ambiente:


Primeiramente foi instalado a biblioteca Pynput, biblioteca esta que permite que o teclado seja monitoramento e haja uma reação do sistema quando uma tecla for pressionada.
Após a instalação foi criado uma pasta com nome Keylogger e colocado nesta pasta o script para a captura das informações digitadas no teclado pelo usuário.
Também foi inserido um script para que seja gerado um arquivo com as informações digitadas e de tempos em tempos estes dados serão enviados por e-mail para o atacante.

Mitigação dos ataques:
Para nos proteger destes tipos de ataques devemos ter alguns cuidados, sendo eles:
- Antivírus sempre atualizado e nunca ativados através de cracker.
- Firewall nas redes e bem configurados.
- Consciencia dos usuários sobre o cuidado que deve-se ter com as Engenharias Sociais, tais como e-mails fraudulentos, arquivos maliciosos e links suspeitos.
