# 🌡️ Dados Climáticos - Cidades com Altas Temperaturas

Uma aplicação web interativa que apresenta uma lista de cidades conhecidas por registrarem temperaturas extremamente altas, utilizando dados climáticos simulados para fins educacionais e de demonstração.

**🔗 Acesso Online:** [https://leandrostanger.github.io/DadosClimaticos/](https://leandrostanger.github.io/DadosClimaticos/)  
**📦 Repositório:** [https://github.com/LeandroStanger/DadosClimaticos](https://github.com/LeandroStanger/DadosClimaticos)

## ✨ Funcionalidades Principais

### 📋 Visualização de Dados Climáticos
- **Lista Específica de Cidades**: Foco em localidades famosas por temperaturas extremas
- **Ranking Térmico**: Ordenação automática das cidades por temperatura (mais quentes primeiro)
- **Dados Detalhados**: Informações como temperatura atual, umidade e condições climáticas
- **Design Temático**: Interface visual que reflete o tema de calor e ambientes desérticos

### 🎯 Experiência do Usuário
- **Design Responsivo**: Adaptação perfeita para desktop, tablet e dispositivos móveis
- **Navegação Intuitiva**: Interface limpa e de fácil compreensão
- **Dados Organizados**: Apresentação clara e hierárquica das informações

## 🚀 Como Utilizar

### Acesso Online Direto
1. Acesse [https://leandrostanger.github.io/DadosClimaticos/](https://leandrostanger.github.io/DadosClimaticos/)
2. Visualize a lista de cidades pré-definidas
3. Observe as temperaturas ordenadas das mais altas para as mais baixas
4. Explore os dados climáticos de cada cidade individualmente

### Execução Local
```bash
# 1. Clone o repositório
git clone https://github.com/LeandroStanger/DadosClimaticos.git

# 2. Acesse o diretório do projeto
cd DadosClimaticos

# 3. Execute a aplicação de uma das seguintes formas:

# Opção A: Abra diretamente no navegador
# (Arraste o arquivo index.html para o navegador)

# Opção B: Use um servidor web local
# Com Python:
python -m http.server 8000
# Acesse: http://localhost:8000

# Com Node.js (http-server):
npx http-server
# Acesse: http://localhost:8080
```

## 🏗️ Arquitetura do Projeto

### Tecnologias Utilizadas
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Hospedagem**: GitHub Pages
- **Controle de Versão**: Git

### Estrutura de Arquivos
```
DadosClimaticos/
├── index.html          # Página principal da aplicação
├── style.css           # Estilos CSS com tema "calor extremo"
├── script.js           # Lógica da aplicação e dados das cidades
├── assets/             # (Opcional) Diretório para recursos
│   ├── images/         # Imagens e ícones
│   └── fonts/          # Fontes personalizadas
└── README.md           # Documentação do projeto
```

### 📊 Conteúdo da Aplicação
A aplicação inclui uma seleção diversificada de cidades conhecidas por suas altas temperaturas:

| Categoria | Exemplos de Cidades | Características |
|-----------|---------------------|-----------------|
| **Cidades Desérticas** | Death Valley (EUA), Timbuktu (Mali) | Regiões áridas com temperatura extrema |
| **Recordes Mundiais** | Furnace Creek (EUA), Basra (Iraque) | Locais que registraram recordes históricos |
| **Regiões Equatoriais** | Singapura, Quito (Equador) | Clima constantemente quente e úmido |

## 🔧 Personalização e Extensão

### Modificando os Dados
Para alterar a lista de cidades ou os dados climáticos, edite o arquivo `script.js`:

```javascript
// Exemplo de estrutura de dados das cidades
const cities = [
    {
        name: "Nome da Cidade",
        country: "País",
        temperature: 45, // Temperatura em °C
        humidity: "15%",
        conditions: "Ensolarado",
        description: "Descrição detalhada..."
    },
    // ... mais cidades
];
```

### Personalizando o Estilo
- **Cores**: Modifique as variáveis CSS no arquivo `style.css`
- **Layout**: Ajuste os breakpoints para responsividade
- **Tipografia**: Altere as fontes para diferentes estilos visuais

## ⚠️ Informações Importantes

### Sobre os Dados
- **Todos os dados climáticos apresentados são FICTÍCIOS**
- Desenvolvido exclusivamente para fins educacionais e de demonstração
- Não substitui fontes meteorológicas oficiais ou em tempo real

### Compatibilidade
- Testado nos principais navegadores modernos (Chrome, Firefox, Safari, Edge)
- Suporte a dispositivos móveis com telas a partir de 320px
- Não requer conexão com APIs externas

## 📈 Possíveis Melhorias Futuras

### Funcionalidades Adicionais
1. **Integração com API meteorológica real** (ex: OpenWeatherMap)
2. **Filtros avançados** por continente, temperatura mínima, etc.
3. **Gráficos interativos** de variação térmica
4. **Modo escuro/claro** para melhor experiência visual
5. **Comparação entre cidades** lado a lado

### Aprimoramentos Técnicos
1. **Framework frontend** (React, Vue.js) para melhor manutenção
2. **Sistema de caching** para melhor performance
3. **Testes automatizados** para validação de dados
4. **Internacionalização** (múltiplos idiomas)

## 👥 Contribuição

Contribuições são bem-vindas! Siga estas etapas:

1. **Faça um Fork** do repositório
2. **Crie uma Branch** para sua feature (`git checkout -b feature/nova-funcionalidade`)
3. **Commit suas mudanças** (`git commit -m 'Adiciona nova funcionalidade'`)
4. **Push para a Branch** (`git push origin feature/nova-funcionalidade`)
5. **Abra um Pull Request**

### Padrões de Código
- Utilize JavaScript ES6+ com sintaxe moderna
- Siga as convenções de nomenclatura do projeto
- Comente trechos de código complexos
- Mantenha a responsividade em todas as alterações

## 📄 Licença
Distribuído sob a licença MIT. Consulte o arquivo `LICENSE` para mais informações.

## 🌐 Contato e Recursos

- **Autor**: Leandro Stanger
- **GitHub**: [@LeandroStanger](https://github.com/LeandroStanger)
- **Projeto Original**: [Repositório DadosClimaticos](https://github.com/LeandroStanger/DadosClimaticos)
- **Aplicação Online**: [Demo no GitHub Pages](https://leandrostanger.github.io/DadosClimaticos/)

---

**⭐ Se este projeto foi útil para você, considere dar uma estrela no repositório!**

*Projeto educativo focado em geografia climática e desenvolvimento web frontend.*
