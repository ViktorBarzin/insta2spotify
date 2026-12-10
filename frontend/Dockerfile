FROM node:22-alpine@sha256:2dcba0c1231f6aeb65339ab6c76a46f4c1e5f697de5a48243abdcbf50edbc498 AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine@sha256:2dcba0c1231f6aeb65339ab6c76a46f4c1e5f697de5a48243abdcbf50edbc498

WORKDIR /app
COPY --from=builder /app/build ./build
COPY --from=builder /app/package*.json ./
# The runtime only needs node: drop the bundled npm (and its vulnerable
# tar/glob/minimatch/sigstore deps) once production deps are installed.
RUN npm ci --production \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

EXPOSE 3000
ENV PORT=3000
ENV ORIGIN=http://localhost:3000
CMD ["node", "build/index.js"]
