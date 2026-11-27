# Arquitetura da aplicação

## O caminho de uma requisição

```mermaid
sequenceDiagram
    participant N as Navegador do paciente
    participant D as Servidor DNS
    participant S as Servidor da Clínica Vida+
    N->>D: clinicavidamais.com.br?
    D-->>N: 203.0.113.42
    N->>S: conexão TCP e TLS na porta 443
    N->>S: GET /consultas/agendar
    S-->>N: 200 OK, HTML da agenda
```

## Evidência do DNS

Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   clinicavidamais.com.br
Address: 191.96.144.89
Name:   clinicavidamais.com.br
Address: 191.101.104.131
Name:   clinicavidamais.com.br
Address: 2a02:4780:1e:e990:bdb9:d1f3:d151:cd73
Name:   clinicavidamais.com.br
Address: 2a02:4780:21:73a:68ad:78fc:55ad:21ea

## Evidência do HTTP

| Método | Recurso solicitado | Status |
|---|---|---|
| GET | (seu recurso 1) | (status real) |
| GET | (seu recurso 2) | (status real) |
| GET | (seu recurso 3) | (status real) |
| GET | (seu recurso 4) | (status real) |

## Cabeçalhos HTTP

## Cabeçalhos HTTP

- Host: clinicavidamais.com.br
- User-Agent: Mozilla/5.0 (Linux; Android 16; Pixel 10) AppleWebKit/537.36 (KHTML, like Gecko) Edg/157.0.0.0 Mobile Safari/537.36
- Content-Type: text/css

## Teste de erro 404

- Recurso: /pagina-que-nao-existe
- Status: 404 Not Found

## Capturas de tela

Adicione as capturas de tela das evidências do Network e DNS.

## Por que utilizar HTTPS?

O formulário de agendamento da Clínica Vida+ precisa utilizar HTTPS para proteger os dados transmitidos entre o paciente e o servidor. Isso é importante porque o formulário pode conter dados pessoais, como nome, telefone e informações relacionadas à saúde. O HTTPS utiliza criptografia para proteger essas informações durante a transmissão, garantindo mais segurança e privacidade aos pacientes.