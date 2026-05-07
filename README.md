# Event Snap

Event Snap is a cloud-native multimedia event platform deployed using Microsoft Azure and WordPress.

## Features
- WordPress frontend hosted on Azure App Service
- Multimedia upload support for images, videos, and audio
- Azure Blob Storage for scalable media file storage
- Gallery page for viewing uploaded content
- Events page for event-based organisation
- Application Insights and Azure Monitor for monitoring
- App Service scaling support

## Azure Services Used
- Azure App Service
- Azure Database for MySQL
- Azure Blob Storage
- Azure Application Insights
- Azure Monitor
- App Service Plan

## Architecture Summary
Users access the Event Snap WordPress website through Azure App Service. Uploaded media files are handled by WordPress and stored in Azure Blob Storage. WordPress data and configuration are stored in Azure Database for MySQL. Monitoring and diagnostics are provided through Application Insights and Azure Monitor.

## Architecture Diagram

![Event Snap Architecture](eventsnap_architecture_diagram.png)
