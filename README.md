# Economic policy uncertainty index for Portugal

**Reference**
Hugo Morão,
An economic policy uncertainty index for Portugal,
International Economics, August 2024, https://doi.org/10.1016/j.inteco.2024.100481

## Construction a EPU index for Portugal 
The construction of Portugal's economic policy uncertainty index follows Baker et al. (2016) methodology for search-based indices. 
This approach measures the frequency of news articles containing keywords from three distinct semantic categories.

1. Economic (E) - This group includes just word "economia". The word "economic" was removed from the search since in portuguese has double meaning.

1. Policy (P) - This group consists of words related with the law-making process such as "Parlamento", "legislação", "regulação", "burocracia", "lei", "governo", "ministério das finanças", "défice", "orçamento", "o imposto".

1. Uncertainty (U) - This group consists of words that convey uncertainty or potential negative sentiment, such
as "incerteza", "instabilidade", "indefinição", "imprevisibilidade", "inseguraça", "risco", and "dúvida".

Additionally, the article must have a word count exceeding 99 but not surpassing 2000 words.
Articles that are summaries of news, corporate digests, calendar
of events, rankings-based content, routine general and market/financial news , news
agency materials, letters, headline-only content, personal announcements, contract tenders,
obituaries, TV/Radio listings are excluded to ensure that only relevant articles are selected.

## Content
`sources.csv` includes the media sources used to build the index, accompanied by their respective start `from` and `end` dates.

## Changelog
1. Oct/24 update - Some words with high false positive potential were removed from the index. 
1. Nov/24 update - Added a version of the index calculated using a MA(3). 
