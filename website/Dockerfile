# Use an official Bun image as the base
# Using 'oven/bun:latest' provides the Bun runtime
FROM oven/bun:latest AS build

# Set the working directory inside the container
WORKDIR /app

# Copy package.json and bun.lockb first to leverage Docker's build cache.
# This ensures dependencies are re-installed only if package.json changes.
COPY package.json bun.lock ./

# Install project dependencies
# 'bun install' reads package.json and installs dependencies
RUN bun install

# Copy the rest of your application's source code into the container
# This copies all files from the directory where the Dockerfile is located
COPY . .

# Build the website
# This assumes your package.json has a "build" script, e.g., "build": "next build" or "build": "vite build"
RUN bun run build

FROM nginx:latest AS runtime

COPY --from=build /app/build /app/build

CMD ["nginx", "-g", "daemon off;"]


