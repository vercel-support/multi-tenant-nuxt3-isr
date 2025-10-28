<template>
  <div class="tenant-page">
    <h1>Welcome to {{ tenant }} Home</h1>
    <div class="tenant-info">
      <p><strong>Tenant:</strong> {{ tenant }}</p>
      <p><strong>Page generated at:</strong> {{ generatedAt }}</p>
      <p><strong>ISR Revalidation:</strong> 60 seconds</p>
    </div>
    
    <div class="content">
      <h2>Tenant-specific Content</h2>
      <p>This page is statically generated for tenant: <code>{{ tenant }}</code></p>
      <p>It will be revalidated every 60 seconds to ensure fresh content.</p>
      
      <!-- Example of tenant-specific data -->
      <div class="tenant-data">
        <h3>Tenant Data</h3>
        <ul>
          <li>Tenant ID: {{ tenant }}</li>
          <li>Theme: {{ tenantData.theme }}</li>
          <li>Features: {{ tenantData.features.join(', ') }}</li>
          <li>Last Updated: {{ tenantData.lastUpdated }}</li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script setup>
// Get the tenant parameter from the route
const route = useRoute()
const tenant = route.params.tenant

console.log({tenant, route})

// Generate some mock tenant-specific data
const tenantData = {
  theme: tenant === 'acme' ? 'blue' : tenant === 'beta' ? 'green' : 'default',
  features: tenant === 'acme' ? ['premium', 'analytics'] : ['basic'],
  lastUpdated: new Date().toISOString()
}

// Current timestamp for display
const generatedAt = new Date().toLocaleString()

// SEO meta
useSeoMeta({
  title: `${tenant} - Home`,
  description: `Welcome to ${tenant} tenant home page`,
  ogTitle: `${tenant} - Home`,
  ogDescription: `Welcome to ${tenant} tenant home page`
})
</script>

<style scoped>
.tenant-page {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
  font-family: system-ui, sans-serif;
}

h1 {
  color: #2c3e50;
  margin-bottom: 1rem;
}

.tenant-info {
  background: #f8f9fa;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 2rem;
  border-left: 4px solid #007bff;
}

.tenant-info p {
  margin: 0.5rem 0;
}

.content {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.tenant-data {
  background: #f1f3f4;
  padding: 1rem;
  border-radius: 6px;
  margin-top: 1rem;
}

.tenant-data ul {
  list-style: none;
  padding: 0;
}

.tenant-data li {
  padding: 0.25rem 0;
  border-bottom: 1px solid #e0e0e0;
}

.tenant-data li:last-child {
  border-bottom: none;
}

code {
  background: #e9ecef;
  padding: 0.2rem 0.4rem;
  border-radius: 3px;
  font-family: 'Monaco', 'Menlo', monospace;
}
</style>
