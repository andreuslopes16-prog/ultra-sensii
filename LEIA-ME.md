# Ultra Sensi para iPhone

App nativo em SwiftUI para iOS 16 ou mais novo.

## 1. Gerar o arquivo .ipa (pelo Windows)

1. Crie um repositório no GitHub.
2. Em **Add file > Upload files**, arraste todo o conteúdo desta pasta, inclusive a pasta `.github`, e confirme.
3. Abra a aba **Actions**, entre em **Gerar IPA** e espere terminar.
4. Baixe **UltraSensi-ipa** no fim da página e extraia o `UltraSensi.ipa`.

Em repositório privado, a compilação consome a cota de minutos do GitHub Actions.

## 2. Instalar no iPhone

1. Instale o Sideloadly (sideloadly.io) no PC e ligue o iPhone pelo cabo.
2. Arraste o `UltraSensi.ipa`, informe seu Apple ID e toque em Start.
3. No iPhone, ligue **Ajustes > Privacidade e Segurança > Modo de Desenvolvedor** e reinicie.
4. Em **Ajustes > Geral > VPN e Gerenciamento de Dispositivo**, confie no seu Apple ID.

Com Apple ID grátis, o app vence em 7 dias; instale de novo por cima para renovar.

## 3. Criar os dois atalhos (uma vez)

O app mostra este passo a passo em **Configurar**.

### Ultra Sensi Motor

1. Se *Entrada do Atalho* contém `reiniciar`: Desligar, opção Reiniciar, e depois Parar Atalho.
2. Se contém `tela`: Definir Reduzir Movimento ativado e Definir Reduzir Transparência ativado.
3. Se contém `wifi`: Definir Wi-Fi ativado.
4. Se contém `dados`: Definir Dados Celulares ativado e Definir Wi-Fi desativado.
5. Se contém `economia`: Definir Modo Pouca Energia ativado. Caso contrário: desativado.
6. Definir Foco: Não Perturbe ativado até ser desativado.
7. Abrir App: o seu jogo.

### Ultra Sensi OFF

1. Definir Modo Pouca Energia desativado.
2. Definir Foco: Não Perturbe desativado.
3. Definir Reduzir Movimento desativado.
4. Definir Reduzir Transparência desativado.
5. Definir Wi-Fi ativado.

## O que o app faz e o que não faz

- Faz direto: ajusta o brilho; mostra temperatura, bateria, espaço livre e Hz da tela; mede o ping da internet.
- Faz pelos atalhos: Pouca Energia, Não Perturbe, movimento, transparência, Wi-Fi e dados.
- Não faz: limpar a RAM, fechar outros apps, liberar FPS ou mexer na mira. O iOS não permite.
