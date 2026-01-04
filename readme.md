

---

# mkcert – Local HTTPS made simple

HTTPS is no longer optional. Modern browsers, APIs, OAuth providers, cookies with SameSite=None, service workers, and many security features require HTTPS to function correctly.

Setting up HTTPS locally is often painful:

* self-signed certificates trigger browser warnings
* OpenSSL commands are error-prone and hard to remember
* certificates don’t match localhost or custom local domains

mkcert solves this problem.

## What is mkcert

mkcert is a small, cross-platform CLI tool that creates locally trusted TLS certificates for development environments.

Instead of generating untrusted self-signed certificates, mkcert:

* creates its own local Certificate Authority (CA)
* installs that CA into your system and browser trust stores

Result:

* real HTTPS
* no browser warnings
* no hacks or insecure flags

mkcert is designed for local development only. It must not be used in production.

## Why mkcert is useful

* Works with localhost, 127.0.0.1, and custom local domains
* Certificates are trusted automatically
* No manual OpenSSL configuration
* Works with Node.js, Java, Nginx, Docker, Kubernetes, reverse proxies
* Cross-platform: Linux, macOS, Windows

## Installing mkcert

### macOS (Homebrew)

```bash
brew install mkcert
brew install nss   # required for Firefox
```

### Linux

Ubuntu / Debian:

```bash
sudo apt install libnss3-tools
sudo snap install mkcert
```

Alternatively, download the binary from the official GitHub releases.

### Windows (Chocolatey)

```powershell
choco install mkcert
```

## Initializing the local CA

After installation, run:

```bash
mkcert -install
```

This command:

* creates a local Certificate Authority
* installs it into the system trust store
* installs it into browser trust stores

You only need to run this once per machine.

## Generating a local certificate

Generate a certificate for a typical local setup:

```bash
mkcert localhost 127.0.0.1 ::1 myapp.local
```

This generates two files:

* localhost+X.pem (certificate)
* localhost+X-key.pem (private key)

You may rename them if needed:

```bash
mv localhost+X.pem cert.pem
mv localhost+X-key.pem key.pem
```

## Using mkcert with Node.js

Example of a minimal HTTPS server.

server.js:

```js
const https = require("https");
const fs = require("fs");

const options = {
  key: fs.readFileSync("key.pem"),
  cert: fs.readFileSync("cert.pem"),
};

https.createServer(options, (req, res) => {
  res.writeHead(200);
  res.end("Hello HTTPS");
}).listen(3000, () => {
  console.log("HTTPS server running on https://localhost:3000");
});
```

Run the server:

```bash
node server.js
```

Open in your browser:

[https://localhost:3000](https://localhost:3000)

You should see no security warning.

## Using mkcert with Nginx (local reverse proxy)

Example Nginx configuration:

```nginx
server {
    listen 443 ssl;
    server_name myapp.local;

    ssl_certificate     /etc/nginx/certs/cert.pem;
    ssl_certificate_key /etc/nginx/certs/key.pem;

    location / {
        proxy_pass http://localhost:3000;
    }
}
```

Restart Nginx, then open:

[https://myapp.local](https://myapp.local)

The connection should be trusted.

## Using mkcert with Kubernetes (local clusters)

mkcert works well with local Kubernetes setups such as kind, minikube, or k3d.

Typical workflow:

1. generate certificates with mkcert
2. create a Kubernetes TLS secret
3. reference the secret in an Ingress

Create the TLS secret:

```bash
kubectl create secret tls myapp-tls \
  --cert=cert.pem \
  --key=key.pem
```

Reference `myapp-tls` in your Ingress resource.

## Common mistakes to avoid

* Do not use mkcert certificates in production
* Do not commit generated private keys
* Remember that trust is local to your machine
* Regenerate certificates if domain names change

## When mkcert is not enough

mkcert is ideal for:

* local development
* demos
* workshops
* CI environments running browsers

For shared environments or production-like staging:

* use cert-manager
* use Let’s Encrypt or an internal PKI

## Final notes

mkcert removes one of the biggest friction points in modern development: local HTTPS.

If you work with:

* OAuth
* cookies
* service workers
* Kubernetes Ingress
* reverse proxies
* frontend frameworks

mkcert should be part of your standard developer toolbox.

Small tool. Big quality-of-life improvement.

---


