# dataforseo-cli

CLI and Ruby library for DataForSEO API. Keyword research (volume, difficulty, CPC) and domain metrics (organic traffic). Results cached 30 days in `_dataforseo/`.

## CLI Usage

```bash
# Single keyword: volume, difficulty, CPC
dataforseo keyword "self driving kit"
# => {"volume": 1200, "difficulty": 45, "cpc": 2.5, "cached": false}

# Batch keywords: volume, difficulty, CPC for each
dataforseo keywords "comma ai" "openpilot" "self driving kit"

# Domain organic traffic estimate (ETV)
dataforseo domain comma.ai
# => {"etv": 5000, "cached": false}
```

## Ruby Library Usage

```ruby
require_relative 'dataforseo'

DataForSEO.get_keyword_metrics("self driving kit")
DataForSEO.get_keywords_batch_metrics(["comma ai", "openpilot"])
DataForSEO.get_domain_metrics("comma.ai")
```

All queries target US/English (location_code 2840, language_code "en").

Requires `.env` with `DATAFORSEO_USERNAME`, `DATAFORSEO_PASSWORD`. See `.env.example`.
