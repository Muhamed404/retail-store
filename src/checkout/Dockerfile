#stage 1
FROM node:26 AS build
WORKDIR /opt
COPY package.json yarn.lock ./
RUN npm install -g yarn@1.22.22
RUN yarn install --frozen-lockfile
COPY . .
RUN yarn build

#stage 2
FROM node:26-slim
WORKDIR /opt
COPY package.json yarn.lock ./
RUN npm install -g yarn@1.22.22
RUN yarn install --production --frozen-lockfile
COPY  --from=build /opt/dist ./dist
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*
RUN groupadd app && useradd -r -g app app 
USER app 
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
    CMD curl -f localhost:8080/health || exit 1 
EXPOSE 8080
CMD ["node", "dist/main.js"] 

