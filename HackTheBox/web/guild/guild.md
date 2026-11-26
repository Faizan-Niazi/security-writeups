# Challenge: Guild (HackTheBox)

**Platform:** HackTheBox (HTB)  
**Category:** Web  
**Vulnerabilities:** Filtered SSTI (Information Disclosure), Weak/Predictable Password Reset Token (Account Takeover), Unfiltered EXIF SSTI (RCE)

**Description:**
Guild is a Flask web challenge where users register, upload an image at `/verification` to wait for approval by the Guild Master (`admin`), and can customize/share their profile. By chaining three vulnerabilities in `views.py` — a filtered Server-Side Template Injection (SSTI) in the profile bio, a predictable unsalted SHA-256 password reset token, and an unfiltered SSTI via the image EXIF `Artist` metadata tag during admin verification — we can take over the `admin` account and achieve Remote Code Execution (RCE) to read `flag.txt`.

**Tools Used:**
- **Browser / Burp Suite** — For interacting with endpoints and inspecting HTTP requests/responses.
- **exiftool** — For injecting the SSTI payload into the image's EXIF `Artist` tag.
- **sha256sum** — For computing the predictable password reset token locally.

---

### Step 1: Initial Enumeration & Verification Flow

Uploading an image (`png`, `jpg`, or `jpeg`) at `/verification` creates a `Verification` database record with `verified=0` (`views.py`) and returns the message:

```text
Welcome to the Guild ! However, please wait until our Guild Master verifies you. Thank you for waiting
```

Only the `admin` user has access to `/admin` and can approve submissions via `POST /verify`. However, accessing `/profile` does **not** check `verified == 1` — having any `Verification` row (even unverified) is sufficient.

---

### Step 2: Filtered SSTI in `/profile` and `/user/<link>` (Admin Email Disclosure)

In `/user/<link>` (`views.py`), the user's `bio` is formatted directly into `shareprofile.html` and passed to `render_template_string` with the SQLAlchemy `User` model exposed in the template context:

```python
return render_template_string(temp % bio, User=User, Email=email, username=query1.username)
```

Before rendering, `checkInput(bio)` blocks common RCE keywords and characters (`__`, `class`, `os`, `config`, `[`, `]`, etc.). However, it **does not** block `{{`, `}}`, `.`, or `User`.

1. Upload any valid `png`, `jpg`, or `jpeg` image at `/verification` so a `Verification` record exists for your account.
2. Navigate to `/profile` and set your **bio** to query the `admin` user's email from the database:
   ```jinja2
   {{ User.query.filter_by(username="admin").first().email }}
   ```
3. Visit `/getlink` to register your share link in `Validlinks`.
4. Open `/user/<your_username>`.

**Result:** The template evaluates the Jinja2 expression and leaks `admin`'s randomly generated email address (`<hex>@master.guild`).

---

### Step 3: Predictable Password Reset Token in `/forgetpassword` (Admin Account Takeover)

In `/forgetpassword` (`views.py`), the password reset token is generated solely by taking the unsalted SHA-256 hash of the user's email address:

```python
reset_url = str(hashlib.sha256(email.encode()).hexdigest())
```

Because there is no secret salt or random token involved, knowing `admin`'s email allows us to compute the exact reset link locally.

1. Submit `admin`'s leaked email (`<hex>@master.guild`) to `POST /forgetpassword`.
2. Compute the SHA-256 hash of the email locally:
   ```bash
   echo -n "<admin_email>" | sha256sum
   ```
3. Navigate to `/changepasswd/<sha256_hash>` and set a new password for the `admin` account.
4. Log in as `admin` at `/login`.

**Result:** Full `admin` account takeover, granting access to `/admin` and the `POST /verify` functionality.

---

### Step 4: Unfiltered SSTI via EXIF `Artist` Tag in `/verify` (RCE -> Flag)

When `admin` clicks **Verify** on a pending submission (`POST /verify` in `views.py`), the server parses the uploaded image's EXIF metadata and passes the `Artist` tag directly to `render_template_string` **without running `checkInput`**:

```python
if "Artist" in exif_table.keys():
    sec_code = exif_table["Artist"]
    ...
    return render_template_string("Verified! {}".format(sec_code))
```

1. Embed a Jinja2 SSTI RCE payload into the `Artist` EXIF tag of a JPG image:
   ```bash
   exiftool -Artist='{{ cycler.__init__.__globals__.os.popen("cat flag.txt").read() }}' image.jpg
   ```
2. Upload the crafted `image.jpg` at `/verification` (register and use a second account if the first account is already pending or verified).
3. Log in as `admin`, go to `/admin`, and click **Verify** on the new submission.

**Result:** The server renders `"Verified! {}".format(sec_code)` through Jinja2, executing `cat flag.txt` and returning the flag in the HTTP response.
