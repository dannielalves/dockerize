# dockerize ![versão v0.16.0](https://img.shields.io/badge/version-v0.16.0-brightgreen.svg) ![Licença MIT](https://img.shields.io/badge/license-MIT-blue.svg)

Utilitário para simplificar a execução de aplicações em contêineres Docker.

O **dockerize** é um utilitário que simplifica a execução de aplicações em contêineres Docker. Ele permite:

- Gerar arquivos de configuração da aplicação durante a inicialização do contêiner, usando modelos (templates) e variáveis de ambiente do contêiner.
- Acompanhar vários arquivos de log e direcioná-los para `stdout` e/ou `stderr`.
- Aguardar que outros serviços estejam disponíveis por TCP, HTTP(S) ou socket Unix antes de iniciar o processo principal.

Um caso de uso comum do dockerize é quando uma aplicação possui um ou mais arquivos de configuração e você deseja controlar alguns valores usando variáveis de ambiente.

Por exemplo, uma aplicação Python que utiliza SQLAlchemy talvez não consiga usar variáveis de ambiente diretamente. Ela pode exigir que a URL do banco de dados seja lida de um arquivo de configurações Python, por meio de uma variável chamada `SQLALCHEMY_DATABASE_URI`. O dockerize permite definir uma variável de ambiente, como `DATABASE_URL`, e atualizar o arquivo Python quando o contêiner iniciar.

Além disso, ele pode adiar a inicialização da aplicação Python até que o contêiner do banco de dados esteja em execução e aceitando conexões na porta TCP.

Outro caso de uso ocorre quando a aplicação grava logs em arquivos específicos do sistema de arquivos, em vez de enviá-los para `stdout` ou `stderr`. Isso dificulta a investigação de problemas usando o comando `docker logs`.

Por exemplo, o NGINX grava, por padrão, os logs em `/var/log/nginx/access.log` e `/var/log/nginx/error.log`. Embora às vezes seja possível contornar isso, encontrar uma solução para cada aplicação pode ser trabalhoso. O dockerize permite especificar quais arquivos de log devem ser acompanhados e para onde seus conteúdos devem ser enviados.

Veja também: [Uma maneira simples de colocar aplicações em contêineres](http://jasonwilder.com/blog/2014/10/13/a-simple-way-to-dockerize-applications/).

## Instalação

Baixe a versão mais recente para o seu contêiner:

- [linux/amd64](https://github.com/dannielalves/dockerize/releases/download/v0.16.0/dockerize-linux-amd64-v0.16.0.tar.gz)
- [linux/armel](https://github.com/dannielalves/dockerize/releases/download/v0.16.0/dockerize-linux-armel-v0.16.0.tar.gz)
- [linux/arm64](https://github.com/dannielalves/dockerize/releases/download/v0.16.0/dockerize-linux-arm64-v0.16.0.tar.gz)
- [linux/armhf](https://github.com/dannielalves/dockerize/releases/download/v0.16.0/dockerize-linux-armhf-v0.16.0.tar.gz)
- [alpine/amd64](https://github.com/dannielalves/dockerize/releases/download/v0.16.0/dockerize-alpine-linux-amd64-v0.16.0.tar.gz)
- [darwin/amd64](https://github.com/dannielalves/dockerize/releases/download/v0.16.0/dockerize-darwin-amd64-v0.16.0.tar.gz)
- [darwin/arm64](https://github.com/dannielalves/dockerize/releases/download/v0.16.0/dockerize-darwin-arm64-v0.16.0.tar.gz)

### Imagem-base Docker

A imagem `dannielalves/dockerize` é baseada em `gcr.io/distroless/static`. O dockerize já está instalado no `$PATH` e pode ser usado diretamente.

```Dockerfile
FROM dannielalves/dockerize
...
ENTRYPOINT dockerize ...
```

### Imagens Ubuntu

```Dockerfile
ENV DOCKERIZE_VERSION v0.16.0

RUN apt-get update \
    && apt-get install -y wget \
    && wget -O - https://github.com/dannielalves/dockerize/releases/download/$DOCKERIZE_VERSION/dockerize-linux-amd64-$DOCKERIZE_VERSION.tar.gz | tar xzf - -C /usr/local/bin \
    && apt-get autoremove -yqq --purge wget && rm -rf /var/lib/apt/lists/*
```

### Imagens Alpine

```Dockerfile
ENV DOCKERIZE_VERSION v0.16.0

RUN apk update --no-cache \
    && apk add --no-cache wget openssl \
    && wget -O - https://github.com/dannielalves/dockerize/releases/download/$DOCKERIZE_VERSION/dockerize-alpine-linux-amd64-$DOCKERIZE_VERSION.tar.gz | tar xzf - -C /usr/local/bin \
    && apk del wget
```

## Uso

O dockerize funciona envolvendo a chamada da sua aplicação por meio das diretivas `ENTRYPOINT` ou `CMD`.

O exemplo a seguir gera `/etc/nginx/nginx.conf` a partir do modelo localizado em `/etc/nginx/nginx.tmpl`, envia `/var/log/nginx/access.log` para `STDOUT` e `/var/log/nginx/error.log` para `STDERR` e inicia o NGINX somente depois de aguardar o host `web` responder na porta TCP `8000`:

```Dockerfile
CMD dockerize -template /etc/nginx/nginx.tmpl:/etc/nginx/nginx.conf -stdout /var/log/nginx/access.log -stderr /var/log/nginx/error.log -wait tcp://web:8000 nginx
```

### Opções de linha de comando

Você pode especificar vários templates usando a opção `-template` mais de uma vez:

```sh
$ dockerize -template template1.tmpl:file1.cfg -template template2.tmpl:file3
```

Os templates podem ser gerados em `STDOUT` quando o destino não é especificado:

```sh
$ dockerize -template template1.tmpl
```

Um template também pode ser um diretório. Nesse caso, todos os arquivos desse diretório serão processados como templates e gravados no diretório de destino com os mesmos nomes. Se o diretório de destino não for informado, a saída será enviada para `STDOUT`. Os arquivos do diretório de origem são processados em ordem alfabética, conforme retornado por `os.ReadDir`.

```sh
$ dockerize -template src_dir:dest_dir
```

Se o arquivo de destino já existir, o dockerize irá sobrescrevê-lo. A opção `-no-overwrite` altera esse comportamento.

```sh
$ dockerize -no-overwrite -template template1.tmpl:file
```

Você pode acompanhar vários arquivos e enviar seus conteúdos para `STDOUT` e `STDERR`, repetindo as opções.

```sh
$ dockerize -stdout info.log -stdout perf.log
```

Se `inotify` não funcionar no seu contêiner, você pode usar `-poll` para verificar periodicamente se os arquivos foram modificados.

```sh
$ dockerize -stdout info.log -stdout perf.log -poll
```

Se o seu arquivo utiliza `{{` e `}}` como parte da própria sintaxe, você pode alterar os delimitadores dos templates usando `-delims`. Ambos os delimitadores devem ser diferentes de vazio.

```sh
$ dockerize -delims "<%:%>" -template template1.tmpl:file
```

Cabeçalhos HTTP podem ser especificados para os protocolos HTTP e HTTPS.

```sh
$ dockerize -wait http://web:80 -wait-http-header "Authorization:Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ=="
```

Use `-version` para exibir a versão e encerrar o programa.

```sh
$ dockerize -version
```

### Combinações de opções

Algumas opções só têm efeito quando usadas junto com outra opção. Se uma opção for informada sem a opção complementar, o dockerize rejeitará a execução na inicialização, exibindo um erro que identifica as duas opções, em vez de ignorar silenciosamente a configuração.

| Opção | Requer |
| --- | --- |
| `-poll` | `-stdout` ou `-stderr` |
| `-no-overwrite` | `-template` |
| `-delims` | `-template` |
| `-timeout` | `-wait` |
| `-wait-retry-interval` | `-wait` |
| `-wait-http-header` | `-wait` |

Essa é uma mudança de comportamento: uma linha de comando que utiliza uma dessas opções sem sua opção complementar agora encerra com código de saída `1`, em vez de executar. Remova a opção sem efeito ou adicione a opção necessária.

## Aguardar outras dependências

É comum, ao usar ferramentas como o [Docker Compose](https://docs.docker.com/compose/), depender de serviços em outros contêineres conectados. No entanto, muitas vezes usar apenas [links](https://docs.docker.com/compose/compose-file/#links) não é suficiente: o contêiner pode já ter iniciado, enquanto os serviços dentro dele ainda não estão prontos. Isso pode causar condições de corrida e levar à criação de scripts de shell improvisados para contornar o problema.

O dockerize permite aguardar serviços usando um protocolo especificado (`file`, `tcp`, `tcp4`, `tcp6`, `http`, `https` ou `unix`) antes de iniciar a aplicação:

```sh
$ dockerize -wait tcp://db:5432 -wait http://web:80 -wait file:///tmp/generated-file
```

Cada URL informada com `-wait` deve seguir um dos formatos abaixo. O dockerize rejeita qualquer outro formato na inicialização, antes de começar a aguardar:

| Protocolo | Formato aceito | Exemplo |
| --- | --- | --- |
| `tcp`, `tcp4`, `tcp6` | `scheme://host:port` (host e porta são obrigatórios) | `tcp://db:5432`, `tcp6://[::1]:8080` |
| `http`, `https` | `scheme://host[:port][/path]` (host obrigatório) | `http://web:80/health` |
| `file` | `file:///abs/path` (caminho absoluto, sem host) | `file:///tmp/generated-file` |
| `unix` | `unix:///abs/path` (caminho absoluto, sem host) | `unix:///var/run/docker.sock` |

Caminhos relativos não são aceitos. Por exemplo, `file://rel/path` é rejeitado porque `rel` seria interpretado como um host. Use `file:///abs/path`.

### Tempo limite (timeout)

Você pode definir por quanto tempo o dockerize deve aguardar os serviços ficarem disponíveis usando o argumento `-timeout #`. O padrão é 10 segundos. Se o tempo limite for atingido e o serviço ainda não estiver disponível, o processo será encerrado com código de saída `1`.

O valor deve ser positivo quando `-wait` é usado. Valores iguais a `0` ou negativos são rejeitados com erro.

```sh
$ dockerize -wait tcp://db:5432 -wait http://web:80 -timeout 10s
```

Por padrão, o dockerize aguarda 1 segundo entre as tentativas de conexão. Use `-wait-retry-interval` para alterar esse intervalo, por exemplo, para tentar com menos frequência quando o serviço demorar a responder. O valor deve ser positivo; valores iguais a `0` ou negativos são rejeitados com erro.

```sh
$ dockerize -wait tcp://db:5432 -timeout 30s -wait-retry-interval 2s
```

Veja [esta discussão](https://github.com/docker/compose/issues/374#issuecomment-126312313) para entender melhor o motivo pelo qual esse recurso não está disponível e não será implementado diretamente no ecossistema Docker.

## Usando templates

Os templates usam [text/template do Go](http://golang.org/pkg/text/template/). Você pode acessar variáveis de ambiente dentro de um template usando `.Env`.

```text
{{ .Env.PATH }} é o meu caminho
```

Também existem algumas funções integradas:

- `default $var $default` — retorna um valor padrão quando o valor não existe. Exemplo: `{{ default .Env.VERSION "0.1.2" }}`
- `contains $map $key` — retorna verdadeiro se o mapa contém a chave. Exemplo: `{{ if contains .Env "HOME" }}`
- `exists $path` — verifica se um caminho de arquivo existe. Exemplo: `{{ exists "/etc/default/myapp" }}`
- `split $string $sep` — divide uma string em um array usando uma string separadora. É um alias de [`strings.Split`][go.string.Split]. Exemplo: `{{ split .Env.PATH ":" }}`
- `replace $string $old $new $count` — substitui ocorrências de uma string por outra. É um alias de [`strings.Replace`][go.string.Replace]. Use `-1` em `$count` para substituir todas as ocorrências. Exemplo: `{{ replace .Env.PATH ":" ";" -1 }}`
- `parseUrl $url` — analisa uma URL e retorna partes como protocolo, esquema e host. É um alias de [`url.Parse`][go.url.Parse].
- `atoi $value` — converte uma string em um número inteiro. Exemplo: `{{ if (gt (atoi .Env.NUM_THREADS) 1) }}`
- `add $arg1 $arg` — realiza uma soma de números inteiros. Exemplo: `{{ add (atoi .Env.SHARD_NUM) -1 }}`
- `isTrue $value` — interpreta o valor como booleano.
- `lower $value` — converte o texto para letras minúsculas.
- `upper $value` — converte o texto para letras maiúsculas.
- `jsonQuery $json $query` — retorna o resultado de uma consulta de seleção em um documento JSON.
- `loop` — cria laços de repetição.

### jsonQuery

Os objetos e campos são acessados pelo nome. Os elementos de arrays são acessados pelo índice entre colchetes (por exemplo, `[1]`). Elementos aninhados são separados por pontos (`.`).

**Exemplos:**

Considere o seguinte JSON em `.Env.SERVICES`:

```json
{
  "services": [
    {
      "name": "service1",
      "port": 8000
    },
    {
      "name": "service2",
      "port": 9000
    }
  ]
}
```

A expressão de template `jsonQuery .Env.SERVICES "services\\.[1]\\.port"` retorna `9000`. Os pontos entre os elementos do caminho são escapados (`\\.`), pois o analisador da consulta divide o caminho por `\\.`; um ponto sem escape não é tratado como separador.

### loop

A função `loop` permite criar laços de repetição dentro de um template. Ela aceita de 1 a 3 argumentos.

```text
# Repetição de 0 até 9
{{ range loop 10 }}
i = {{ . }}
{{ end }}

# Repetição de 5 até 9
{{ range $i := loop 5 10 }}
i = {{ $i }}
{{ end }}

# Repetição de 5 até 9, avançando de 2 em 2
{{ range $i := loop 5 10 2 }}
i = {{ $i }}
{{ end }}
```

## Licença

MIT

[go.string.Split]: https://golang.org/pkg/strings/#Split
[go.string.Replace]: https://golang.org/pkg/strings/#Replace
[go.url.Parse]: https://golang.org/pkg/net/url/#Parse
[go.url.URL]: https://golang.org/pkg/net/url/#URL
