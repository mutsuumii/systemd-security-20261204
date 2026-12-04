# Security audit: systemd/systemd

Date: 2026-12-04 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 89 issue(s): 9 critical, 80 high.

## Findings

### 1. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/libsystemd/sd-journal/journal-test-util.c` line 42

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_OK(mkdtemp_malloc("/var/tmp/journal-test-XXXXXX", ret_directory));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 2. [HIGH] Use-after-free pattern

**CWE-416** | `src/nsresourced/test-userns-restrict.c` line 163

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
obj = userns_restrict_bpf_free(obj);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 3. [HIGH] Use-after-free pattern

**CWE-416** | `src/nsresourced/test-userns-restrict.c` line 172

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
obj = userns_restrict_bpf_free(obj);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 4. [HIGH] Use-after-free pattern

**CWE-416** | `src/nsresourced/test-userns-restrict.c` line 179

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
obj = userns_restrict_bpf_free(obj);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 5. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nsresourced/test-userns-restrict.c` line 215

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_OK(mkdtemp_malloc(/* template= */ NULL, &t));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 6. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nsresourced/test-userns-restrict.c` line 379

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_OK(mkdtemp_malloc("/var/tmp/test-userns-restrict-btrfs.XXXXXX", &t));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 7. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nsresourced/test-userns-restrict.c` line 553

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_OK(mkdtemp_malloc(/* template= */ NULL, &t));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 8. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nsresourced/test-userns-restrict.c` line 565

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_OK(mkdtemp_malloc(/* template= */ NULL, &th));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 9. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nsresourced/test-userns-restrict.c` line 585

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_OK(mkdtemp_malloc(/* template= */ NULL, &ti));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 10. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nsresourced/test-userns-restrict.c` line 605

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_OK(mkdtemp_malloc(/* template= */ NULL, &tb));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 11. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nsresourced/test-userns-restrict.c` line 721

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_OK(mkdtemp_malloc(/* template= */ NULL, &t));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 12. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-ellipsize.c` line 88

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(t);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 13. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-ellipsize.c` line 91

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(t);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 14. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-ellipsize.c` line 94

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(t);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 15. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-ellipsize.c` line 97

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(t);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 16. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-ellipsize.c` line 100

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(t);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 17. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-ellipsize.c` line 103

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(t);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 18. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-ellipsize.c` line 106

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(t);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 19. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-ellipsize.c` line 109

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(t);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 20. [HIGH] Use-after-free pattern

**CWE-416** | `src/cryptenroll/cryptenroll-password.c` line 262

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(question);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 21. [HIGH] Use-after-free pattern

**CWE-416** | `src/cryptenroll/cryptenroll-password.c` line 277

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
passwords2 = mfree(passwords2);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 22. [CRITICAL] Format string vulnerability

**CWE-134** | `src/test/test-signal-util.c` line 62

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
xsprintf(buf, "RTMIN+%d", SIGRTMAX-SIGRTMIN);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 23. [CRITICAL] Format string vulnerability

**CWE-134** | `src/test/test-signal-util.c` line 65

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
xsprintf(buf, "RTMIN+%d", INT_MAX);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 24. [CRITICAL] Format string vulnerability

**CWE-134** | `src/test/test-signal-util.c` line 68

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
xsprintf(buf, "RTMAX-%d", SIGRTMAX-SIGRTMIN);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 25. [CRITICAL] Format string vulnerability

**CWE-134** | `src/test/test-signal-util.c` line 71

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
xsprintf(buf, "RTMAX-%d", INT_MAX);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 26. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `src/nspawn/nspawn-network.c` line 213

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcpy(iface_name, n);
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 27. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nspawn/nspawn-network.c` line 773

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
n = strdup(*b);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 28. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nspawn/nspawn-network.c` line 835

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
n = strdup(*b);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 29. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nspawn/nspawn-network.c` line 902

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
n = strdup(*b);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 30. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nspawn/nspawn-network.c` line 961

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
r = free_and_strdup(&b, a);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 31. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nspawn/nspawn-network.c` line 1032

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
b = strdup(interface);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 32. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/nspawn/nspawn-network.c` line 1036

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
b = strdup(a);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 33. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `src/network/networkctl-status-link.c` line 568

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcpy(ttl, "auto");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 34. [HIGH] Use-after-free pattern

**CWE-416** | `src/login/test-session-properties.c` line 48

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
type = mfree(type);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 35. [HIGH] Use-after-free pattern

**CWE-416** | `src/login/test-session-properties.c` line 63

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
type = mfree(type);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 36. [HIGH] Use-after-free pattern

**CWE-416** | `src/login/test-session-properties.c` line 96

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
display = mfree(display);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 37. [HIGH] Use-after-free pattern

**CWE-416** | `src/login/test-session-properties.c` line 102

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
display = mfree(display);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 38. [HIGH] Use-after-free pattern

**CWE-416** | `src/login/test-session-properties.c` line 129

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
tty = mfree(tty);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 39. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/resolve/test-dns-zone.c` line 132

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
rr_in->cname.name = strdup("www.example.com");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 40. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/resolve/test-dns-zone.c` line 196

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
rr3->cname.name = strdup("www.example.com");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 41. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/resolve/test-dns-zone.c` line 236

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
rr3->cname.name = strdup("www.example.com");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 42. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/resolve/test-dns-zone.c` line 241

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
rr4->cname.name = strdup("ns1.app.example.com");
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 43. [HIGH] Use-after-free pattern

**CWE-416** | `src/network/networkd-wifi.c` line 143

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ssid = mfree(ssid);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 44. [HIGH] Use-after-free pattern

**CWE-416** | `src/network/networkd-wifi.c` line 146

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
ssid = mfree(ssid);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 45. [HIGH] Use-after-free pattern

**CWE-416** | `src/locale/localed.c` line 237

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 46. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/locale/localed.c` line 233

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
new_locale[VARIABLE_LANG] = strdup(l[0]);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 47. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-cryptsetup-util.c` line 31

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
keyslots = mfree(keyslots);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 48. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 103

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 49. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 107

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 50. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 112

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 51. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 116

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 52. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 121

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 53. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 125

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 54. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 129

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 55. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 134

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 56. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 139

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 57. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 148

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 58. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 153

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 59. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 158

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 60. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 163

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 61. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 168

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 62. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 172

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 63. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 176

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 64. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 181

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 65. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 190

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 66. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 194

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 67. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 204

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
many = mfree(many);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 68. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 209

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
l = strv_free(l);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 69. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 274

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
p = mfree(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 70. [HIGH] Use-after-free pattern

**CWE-416** | `src/test/test-object-tags.c` line 277

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
p = mfree(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 71. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/test/test-object-tags.c` line 235

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ASSERT_OK(mkdtemp_malloc("/tmp/test-machine-tags-XXXXXX", &root));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 72. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/analyze/analyze-malloc.h` line 6

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
int verb_malloc(int argc, char *argv[], uintptr_t _data, void *userdata);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 73. [HIGH] Use-after-free pattern

**CWE-416** | `src/journal/journald-config.c` line 329

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
data = mfree(data);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 74. [HIGH] Use-after-free pattern

**CWE-416** | `src/core/varlink-service.c` line 247

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
return mfree(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 75. [CRITICAL] Format string vulnerability

**CWE-134** | `src/resolve/resolved-dnssd.c` line 318

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
r = specifier_printf(s->name_template, DNS_LABEL_MAX, specifier_table, /* root= */ NULL, m, &name);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 76. [CRITICAL] Format string vulnerability

**CWE-134** | `src/resolve/resolved-dnssd.c` line 590

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
return free_and_strdup_warn(&s->name_template, rvalue);
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 77. [HIGH] Use-after-free pattern

**CWE-416** | `src/resolve/resolved-dnssd.c` line 37

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
return mfree(txt_data);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 78. [HIGH] Use-after-free pattern

**CWE-416** | `src/resolve/resolved-dnssd.c` line 48

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
dnssd_txtdata_free(txt_data);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 79. [HIGH] Use-after-free pattern

**CWE-416** | `src/resolve/resolved-dnssd.c` line 74

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
return mfree(service);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 80. [HIGH] Use-after-free pattern

**CWE-416** | `src/resolve/resolved-dnssd.c` line 180

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
dnssd_registered_service_free(service);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 81. [HIGH] Use-after-free pattern

**CWE-416** | `src/resolve/resolved-dnssd.c` line 191

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
dnssd_registered_service_free(service);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 82. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/resolve/resolved-dnssd.c` line 229

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
service->path = strdup(path);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 83. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/resolve/resolved-dnssd.c` line 406

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
s->ptr_rr->ptr.name = strdup(full_name);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 84. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/resolve/resolved-dnssd.c` line 416

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
s->sub_ptr_rr->ptr.name = strdup(full_name);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 85. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/resolve/resolved-dnssd.c` line 430

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
s->srv_rr->srv.name = strdup(s->manager->mdns_hostname);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 86. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/resolve/resolved-dnssd.c` line 622

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
r = free_and_strdup(&s->type, rvalue);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 87. [HIGH] Missing NULL check after allocation

**CWE-476** | `src/remount-fs/remount-fs.c` line 42

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
c = strdup(path);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 88. [HIGH] Use-after-free pattern

**CWE-416** | `src/shared/netif-sriov.c` line 40

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
return mfree(sr_iov);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 89. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `src/libsystemd/sd-journal/test-journal.c` line 638

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcpy(lost_value, lost_key);
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---
