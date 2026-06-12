# Personalizando Dashboard e Idioma

## Visão Geral

Este documento descreve duas personalizações essenciais no **Google Cloud Platform (GCP)**:

1. **Personalização do painel (dashboard)** – para visualizar rapidamente as atividades, recomendações e métricas mais relevantes.
2. **Configuração de idioma e região** – para ajustar a interface ao português do Brasil e formatos locais de data, hora e números.

Essas configurações melhoram a experiência do dia a dia, especialmente para times que utilizam a GCP em conjunto com as organizações e orçamentos definidos nos READMEs anteriores.

---

## Tecnologias Utilizadas

| Tecnologia | Finalidade |
|------------|------------|
| **GCP Console** | Interface web para personalização do painel e idioma |
| **Cloud Monitoring** | Exibição de gráficos e métricas personalizadas |
| **Error Reporting** | Monitoramento de erros nas aplicações |
| **Preferências do usuário** | Configurações de idioma, região e formatos |

---

## Primeira Imagem – Personalização do Painel (Dashboard)

A imagem abaixo mostra o **painel personalizado** do GCP Console, com atividades recentes, recomendações, gráficos e notícias.

![Painel personalizado do GCP](.//images/01_Painel_personalizado.jpg)

### Explicação da primeira imagem

Conforme ilustrado na **imagem acima**, o painel está organizado nas seguintes seções:

#### 1. Atividade e Recomendações
A seção "Vamos começar" apresenta ações rápidas sugeridas pela plataforma:

| Ação | Descrição |
|------|------------|
| **API** | Explorar APIs ativas no projeto |
| **Implante uma solução predefinida** | Usar soluções prontas do GCP |
| **Adicione geração dinâmica de registros** | Logging avançado para aplicações |
| **Monitore erros com o Error Reporting** | Configurar captura de erros |
| **Implante um app "Hello World"** | Testar deploy simples |
| **Inicie uma VM rapidamente** | Criar instância Compute Engine |
| **Crie um bucket do Cloud Storage** | Armazenamento de objetos |
| **Criar uma função do Cloud Run** | Serverless functions |
| **Instale o Cloud SDK** | Ferramentas de linha de comando |

> 🔗 No final da lista, há um link para **"Explorar todos os tutoriais"**.

#### 2. Gráfico Personalizado – "Dev - Novo"
O gráfico exibe métricas ao longo do tempo (ex: 5:15, 5:30, 5:45, 6:00):

- Representa alguma métrica personalizada configurada (ex: uso de CPU, requisições, latência).
- Possui um link **"Ir para o painel do SQL"** para detalhamento.

#### 3. Monitoramento e Erros
- **"Ver todos os painéis"** – acesso rápido ao Cloud Monitoring.
- **"Relatório de erros"** – exibe "Nenhum sinal de erro" com um link para configurar o Error Reporting.

#### 4. Notícias
O painel também exibe as últimas notícias do setor:
- Impulsionando a próxima era da IA confidencial (há 13 horas)
- Transforme dashboards em experiências de dados interativas com os agentes do Looker (há 17 horas)
- ShinyHunters ataca o setor educacional com exploit do Oracle PeopleSoft

---

## Segunda Imagem – Configuração de Idioma e Região

A imagem abaixo mostra a tela de **Preferências do usuário > Idiomas**, onde é possível ajustar o idioma da interface e os formatos regionais.

![Configuração de idioma e região](.//images/02_Idioma_Configuracao.jpg)

### Explicação da segunda imagem

Conforme ilustrado na **imagem acima**, as configurações disponíveis são:

| Configuração | Valor selecionado | Descrição |
|--------------|-------------------|------------|
| **Idioma** | Português (Brasil) | Interface do GCP em português brasileiro |
| **Formato de data** | Idioma padrão (14 de março de 2015) | Exemplo: "14 de março de 2015" |
| **Formato de hora** | Idioma padrão (15:45) | Formato 24 horas |
| **Formato de número** | Idioma padrão (1.234,56) | Separador decimal: vírgula; separador de milhar: ponto |

#### Caminho para acessar esta tela
