# 🔎 Advanced Search in the Anime List  

The app supports **advanced local search** with multiple operators.  
You can filter anime by **title** or **tags** using flexible expressions.  

---

## ✅ Available Operators  

- **Simple word** → matches if the title or a tag contains this word  
```
action
```
→ All anime with *action* in the title or tags. 

- **Mandatory (`+`)** → the term must be present  
```
+isekai
```
→ Must contain *isekai*.  

- **Exclusion (`-`)** → the term must not be present  
```
-romance
```
→ Excludes anime with *romance*.  

- **OR (`|`)** → at least one of the terms separated by `|` must match  
```
adventure|fantasy
```
→ Must contain *adventure* **or** *fantasy*.  

---

## 🔗 Combining Operators  

You can combine multiple operators in a single query.  
Each word (separated by a space) is evaluated, and **all must be true** (implicit `AND`).  

Examples:

```
+isekai -romance
```
→ Must contain *isekai* **and** must not contain *romance*.  

```
+isekai adventure|fantasy
```
→ Must contain *isekai* **and** (either *adventure* or *fantasy*).  

```
+isekai -romance adventure|-mystery
```
→ Must contain *isekai*  
→ Must not contain *romance*  
→ And (has *adventure* **OR** does not have *mystery*).  

---

## ⚙️ Parsing Rules

- Spaces separate conditions (**AND** by default).
- `+` makes a term **mandatory**.
- `-` makes a term **forbidden**.
- `|` creates an **OR** (at least one condition must match).
- `|` works with `+` or `-` conditions as well.

Complex example:

```
+isekai -romance action|+fantasy|-mystery
```
→ Must contain *isekai*  
→ Must not contain *romance*  
→ And (has *action* **OR** must contain *fantasy* **OR** does not have *mystery*)  