FROM node:26.15.0-alpine AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY docs/package.json docs/
# node:26 images no longer bundle corepack; install the pnpm version pinned in package.json's packageManager
RUN npm install -g "pnpm@$(node -p "require('./package.json').packageManager.split('@')[1]")"
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build
# The docs build uses the Dory version pinned in docs/package.json and documents
# the library built from this source, not a published @clidey/ux.
# docs/dory.json is set up for GitHub Pages (clidey.github.io, basePath "/ux");
# this image serves the docs at ux.clidey.com/docs, so build them for that.
RUN node -e "const f='docs/dory.json',fs=require('fs'),c=JSON.parse(fs.readFileSync(f,'utf8'));c.url='https://ux.clidey.com';c.basePath='/docs';fs.writeFileSync(f,JSON.stringify(c,null,2)+'\n')" \
    && pnpm docs:build

FROM nginx/nginx-unprivileged:1.31.10-alpine
USER root
RUN rm /etc/nginx/conf.d/default.conf
COPY k8s/config/nginx-default.conf /etc/nginx/nginx.conf
COPY --from=builder /app/dist /usr/share/nginx/html
COPY --from=builder /app/docs/dist /usr/share/nginx/html/docs
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/ || exit 1
USER nginx

CMD ["nginx", "-g", "daemon off;"]
