# Gestor de Prendas

Primeira versão estática em português de Portugal, sem servidor de dados ou dependências. Guarda eventos, pessoas e prendas no navegador. Não sincroniza entre dispositivos. Exporta cópias JSON regularmente.

## Testar localmente

Com Python 3, executa `python -m http.server 8000` na pasta do projeto e abre `http://localhost:8000`. Não abras o HTML diretamente por `file://`. Para testar offline, espera que o service worker esteja ativo e recarrega a página com a rede desligada. Verifica a opção de instalação no navegador; o suporte a ícones e instalação deve ser confirmado em iOS e Android.

## Caso de aceitação

Cria Natal com 100 €. Regista vinho comprado por 10 € para João, chocolates comprados por 15 € para Maria e um brinquedo por comprar estimado em 10 € para Manuel. Confirma 25 € gastos, 35 € previstos e saldo previsto de 65 €. Regista a compra do brinquedo por 12 € e confirma 37 € gastos e saldo de 63 €. Exporta os dados e valida a importação noutro perfil do navegador.

## Publicação

Serve a pasta num alojamento estático por HTTPS. O commit não ativa alojamento. Ao alterar os ficheiros da app, incrementa a versão da cache em `sw.js`. A versão inicial não inclui sincronização, arquivo de eventos, notas ou links por prenda.
