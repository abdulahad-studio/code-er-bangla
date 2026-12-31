# কীভাবে contribute করবা (বাংলায়)

তোমার প্রথম pull request হলে স্বাগতম! একটা term যোগ করলেই হবে।

## ধাপ
1. এই repo-র **Fork** বাটনে চাপ দাও (তোমার account-এ copy হবে)
2. `data/terms.json` file খোলো, শেষে তোমার term যোগ করো এই format-এ:

```json
{
  "term": "Variable",
  "bangla": "চলক — যেখানে মান (value) রাখা হয়",
  "explain": "একটা বাক্সের মতো। নাম দিয়ে মান রাখো, পরে বদলাতেও পারো।",
  "example": "let boyosh = 23;",
  "category": "basic"
}
```

3. Commit করে **Pull Request** খোলো, title: `Add term: Variable`
4. আমরা review করে merge করবো, ভুল থাকলে comment-এ বলে দেবো ঠিক করতে

## নিয়ম
- এক PR-এ একটা term
- ব্যাখ্যা নিজের ভাষায়, copy-paste নয়
- Example code যেন সত্যি চলে
- আগে থেকে আছে এমন term আবার যোগ করো না (search করে দেখো)
