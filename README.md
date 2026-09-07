# Track Time — instaladores

Este repositório guarda só os **APK** do Track Time. É aqui que o próprio app
procura atualização; o código-fonte fica em repositório privado.

**[⬇️ Baixar a versão mais recente](https://github.com/AdilsonQuero/TrackTime-releases/releases/latest)**

---

## O que é o app

Calendário e linha do tempo de localização para Android, com **todos os dados no
próprio aparelho** — um banco SQLite local, sem conta, sem servidor e sem nuvem.
Ele responde onde você esteve, quando, por quanto tempo e como se deslocou,
juntando o GPS do aparelho, as fotos e vídeos da galeria (data e coordenada do
EXIF), a exportação da Google Timeline, a agenda por iCal e o que você anota à
mão.

Mapa offline próprio (com download de área e relevo local), rastreio em dois
canais — checkpoints de presença e trilha fina para trabalho de campo —,
estatísticas, mapas de calor por país, estado e município, e exportação em KML e
GPX.

## Como instalar

1. Baixe o `.apk` da [última release](https://github.com/AdilsonQuero/TrackTime-releases/releases/latest).
2. O Android vai avisar que a origem é desconhecida — autorize a instalação
   **para o navegador ou o gerenciador de arquivos** de onde você abriu o
   arquivo. É o caminho normal de um app fora da Play Store.
3. Abra e conceda as permissões que ele pedir. Todas são para funcionar sem
   internet: localização (inclusive em segundo plano, se você ligar o rastreio),
   fotos e vídeos (data e coordenada), e calendário se for exportar viagens.

**Atualizar não apaga nada.** Todas as versões são assinadas com a mesma chave,
então o APK novo instala por cima e o banco continua onde estava. O app também
checa sozinho, uma vez por dia, se há versão nova — e o botão manual fica em
**Configurações → Sobre → Buscar atualização**.

## Versões

As versões `1.x` são **beta**: quando o app for para a Play Store ele vira o 1.0
oficial. Cada release traz as notas do que mudou, e elas também ficam dentro do
app em **Configurações → Sobre → a linha da versão**.

## Antes de instalar, saiba

- **Só Android.** Não há versão para iOS.
- **Seus dados são seus, e só seus** — nada sai do aparelho. Isso também quer
  dizer que **desinstalar apaga tudo**: faça um backup antes
  (**Configurações → Dados → Backup**), que grava um arquivo na pasta que você
  escolher.
- O rastreio em segundo plano usa GPS, e GPS gasta bateria. O modo adaptativo
  (padrão) grava um ponto a cada 15 minutos; o constante, um por segundo, e é o
  que se liga numa saída a campo.

## Problemas ou sugestões

Abra uma [issue](https://github.com/AdilsonQuero/TrackTime-releases/issues)
dizendo a versão instalada (ela aparece em Configurações → Sobre) e o que
aconteceu.
