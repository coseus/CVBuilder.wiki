### Why does Streamlit rerun often?

Normal behavior. Only `st.rerun()` on:

- profile change
- apply actions

---

### Why does coverage show 0%?

- JD too short
- Wrong language detected
- Skills empty

---

### Why did executable open many processes?

Fixed by:

- single Streamlit instance
- fixed port
- browser open guard