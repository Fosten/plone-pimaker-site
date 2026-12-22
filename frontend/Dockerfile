# syntax=docker/dockerfile:1
ARG VOLTO_VERSION
FROM plone/frontend-builder:${VOLTO_VERSION} as builder

COPY --chown=node packages/volto-pimaker-site /app/packages/volto-pimaker-site
COPY --chown=node .pnpmfile.cjs volto.config.js package.json mrs.developer.json pnpm-workspace.yaml pnpm-lock.yaml /app/

RUN --mount=type=cache,id=pnpm,target=/app/.pnpm-store,uid=1000 <<EOT
     set -e
     # Keep pnpm from asking to recreate the image's node_modules, when the
     # project uses another pnpm version: there's no TTY here.
     export CI=true
     pnpm dlx mrs-developer missdev --no-config --fetch-https
     pnpm install --frozen-lockfile
     pnpm build:deps
     pnpm build
     pnpm prune --prod
EOT

FROM plone/frontend-prod-config:${VOLTO_VERSION}

LABEL maintainer="Brian Davis <info@pimaker.org>" \
      org.label-schema.name="plone-pimaker-site-frontend" \
      org.label-schema.description="Plone PiMaker Site frontend image." \
      org.label-schema.vendor="Brian Davis"

COPY --from=builder /app/ /app/
