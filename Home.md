O objetivo dessa documentação é facilitar a instalação e debug do serviço de Prontuário Eletrênico do Cidadão (PEC) - Sistema Único de Saúde (SUS) em sistema operacional Linux. O PEC é um sistema de registros em saúde com foco em Atenção Primária á Saúde, desenvolvido pelo laboratório Bridge da Universidade Federal de Santa Catarina (UFSC).

## Links relevantes

Por muitas vezes temos dificuldade de instalação por ser de difícil localização a documentação dessa instalação, porém a empresa já tem alguns artigos com explicações que podem ajudar:

[[LINUX] Instalação do e-SUS APS PEC](https://esusaps.freshdesk.com/support/solutions/articles/48001219294)  
[Como instalar o e-SUS APS em 2 Servidores separados](https://esusaps.freshdesk.com/support/solutions/articles/48001205354)

## Fatos relevantes

1. O sistema cria um cache de instalação em `/etc/pec.config` que pode dificultar algumas ações de instalação e reinstalação, se o que você estiver fazendo não se tratar de uma atualização, mas sim de uma instalação ou reinstalação é crucial apagar esse arquivo de configurações
2. As funcionalidades `-restore` e `-backup` só funcionam para instalação padrão. Uma **instalação padrão** pressupõe que você vai utilizar o banco de dados instalado pela própria aplicação (postgresql 9.6)