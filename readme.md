<h3 align="center"> <img src="https://raw.githubusercontent.com/felip3fl/felip3fl/d3fc7831c647a88ff79c6d6d8f1041014bb71028/Material/FL/FLmetroDefault.svg" width="160px" align="center" ><BR><BR>WinUI
<BR><BR>
  <img src="https://img.shields.io/badge/STATUS-FINALIZADO-ff265c" alt="Status: FINALIZADO">
  <img src="https://img.shields.io/badge/PROJECT%20VERSION-1.0.0-ff262f" alt="Project version: 1.0.0">
<BR><BR>
</h3>

## 📃 Descrição do projeto

<p align="justify">
Este é um projeto de estudos dedicado ao desenvolvimento de aplicações desktop modernas para Windows utilizando <strong>WinUI 3</strong>, <strong>Windows App SDK</strong>, <strong>C#</strong> e <strong>.NET 6</strong>. O repositório está organizado em módulos progressivos (do módulo 02 ao 13, na pasta <code>Source</code>), acompanhando a construção passo a passo da aplicação <strong>WiredBrainCoffee.CustomersApp</strong>, com versões <em>before</em> e <em>after</em> de cada etapa e slides de apoio em PDF. Ao longo dos módulos são explorados conceitos essenciais como XAML, construção de interfaces responsivas, <code>UserControls</code>, <em>Data Binding</em> (<code>x:Bind</code>), arquitetura <strong>MVVM</strong>, <em>Commands</em>, recursos reutilizáveis, <em>Data Templates</em>, Injeção de Dependência, estilização com temas Claro/Escuro, customização de <em>Control Templates</em> e depuração de aplicações WinUI.
</p>

<br>

## :hammer: Funcionalidades do projeto

- `Gerenciamento de Clientes`: Listagem assíncrona, visualização de detalhes, adição, edição em tempo real e remoção de clientes (Nome, Sobrenome e indicador de Desenvolvedor).
- `Arquitetura MVVM e Commands`: Separação de responsabilidades com `MainViewModel`, `CustomerItemViewModel`, `ViewModelBase` (`INotifyPropertyChanged`) e comandos personalizados via `DelegateCommand` (`ICommand`).
- `Alternância de Tema (Claro / Escuro)`: Troca dinâmica entre os modos *Light* e *Dark* em tempo de execução utilizando `ThemeDictionaries` e `RequestedTheme`.
- `Navegação Lateral Dinâmica`: Reposicionamento do painel de lista de clientes entre os lados esquerdo e direito da janela com atualização dinâmica de ícones.
- `Injeção de Dependência`: Configuração de serviços (`MainWindow`, `MainViewModel` e `ICustomerDataProvider`) via `Microsoft.Extensions.DependencyInjection` na inicialização da aplicação.
- `Componentização e Estilização Customizada`: Cabeçalho reutilizável (`HeaderControl`), dicionários de recursos (`Brushes.xaml` e `Styles.xaml`), `DataTemplate` personalizado para itens da lista e `ControlTemplate` customizado com `VisualStateManager`.
- `Estrutura Modular de Estudos`: Organização didática em 12 módulos (`Source/02` a `Source/13`) contendo demos *before*/*after* e slides em PDF para revisão de cada tópico.

<br>

## 📁 Acesso ao projeto

Você pode acessar o código-fonte do projeto clonando o repositório ou baixando os arquivos diretamente pelo GitHub:

```bash
git clone https://github.com/felip3fl/WinUI.git
```

Os projetos de cada etapa de estudo estão disponíveis dentro da pasta `Source`, organizados por módulo (`02` a `13`). A versão completa mais recente da aplicação encontra-se em `Source/12/demos/after` (e `Source/13/demos/before`).

<br>

## 🛠️ Abrir e rodar o projeto

### Pré-requisitos

- **Sistema Operacional**: Windows 10 versão 1809 (build 17763) ou superior (recomendado Windows 10 2004 / Windows 11).
- **SDK**: [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0).
- **IDE**: [Visual Studio 2022](https://visualstudio.microsoft.com/) com as seguintes cargas de trabalho instaladas:
  - *Desenvolvimento para desktop com .NET* (`.NET desktop development`);
  - *Desenvolvimento da Plataforma Universal do Windows* (*Universal Windows Platform development*), incluindo o componente **Windows App SDK C# Templates** / **Single-project MSIX Packaging Tools**.

### Passos para executar

1. Clone ou baixe este repositório em sua máquina local.
2. Navegue até o módulo desejado (por exemplo, `Source/12/demos/after`) e abra o arquivo de solução `WiredBrainCoffee.CustomersApp.sln` no **Visual Studio 2022**.
3. Aguarde a restauração automática dos pacotes NuGet (ou clique com o botão direito na solução e selecione **Restaurar Pacotes NuGet**).
4. Na barra superior do Visual Studio, selecione a arquitetura compatível com o seu sistema (`x64`, `x86` ou `arm64`).
5. Pressione **F5** (ou clique em **Iniciar**) para compilar e executar a aplicação `WiredBrainCoffee.CustomersApp`.

<br>  

## ✔️ Técnicas e tecnologias utilizadas
<p align="justify">
<img width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" alt="C#">
&nbsp;&nbsp;<img width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dotnetcore/dotnetcore-original.svg" alt=".NET">
&nbsp;&nbsp;<img width="80" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" alt="Git">
&nbsp;&nbsp;<img width="80" src="https://raw.githubusercontent.com/felip3fl/felip3fl/1a6a66b6a143aab342cf2df18f56d8c1c7e6c8fb/Material/Icon/visual-studio.svg" alt="Visual Studio">
&nbsp;&nbsp;<img width="80" src="https://raw.githubusercontent.com/felip3fl/felip3fl/1a6a66b6a143aab342cf2df18f56d8c1c7e6c8fb/Material/Icon/vscode.svg" alt="Visual Studio Code">
</p>

- `C#` (com *Nullable Reference Types* habilitado)
- `.NET 6` (`net6.0-windows10.0.19041.0`)
- `WinUI 3` e `XAML`
- `Windows App SDK` (`Microsoft.WindowsAppSDK 1.0.0`)
- `Microsoft.Extensions.DependencyInjection` (`6.0.0`)
- `Padrão MVVM` (*Model-View-ViewModel*) com *Data Binding* compilado (`x:Bind`) e `ICommand`
- `Empacotamento MSIX` (*Single-project MSIX Packaging Tools* — `x86`, `x64` e `arm64`)
- `Visual Studio 2022` e `Git`

<br>  

## Autor

| [<img src="https://github.com/felip3fl/felip3fl/blob/main/Material/Nick/nick1.jpg?raw=true" width=115><br><sub>Felipe Lima</sub>](https://github.com/felip3fl) | 
| :---: 

<br>

## Licença

<i><h6>Todos os direitos reservados. O autor permite apenas a visualização do código, sendo proibida qualquer utilização do mesmo, no todo ou em parte.</h6></i>
