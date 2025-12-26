# Deployment & DevOps

## Production Deployment

### Hosting

**Frontend:** Vercel
**Backend:** Vercel/AWS
**Database:** Supabase (PostgreSQL)
**Storage:** Supabase Storage / AWS S3

### Deployment Steps

1. **Push to GitHub**
   ```bash
   git push origin main
   ```

2. **Automatic CI/CD**
   - GitHub Actions triggers build
   - Tests run automatically
   - Deployment to Vercel on success

3. **Environment Configuration**
   - Set production environment variables in Vercel
   - Configure Supabase production database
   - Enable security features (SSL, HTTPS)

### Production Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=prod_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=prod_anon_key
SUPABASE_SERVICE_ROLE_KEY=prod_service_key
NEXT_PUBLIC_APP_URL=https://crowdup.app
```

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
name: Build and Deploy
on:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: npm run build
```

## Monitoring & Observability

### Error Tracking
- **Tool:** Sentry
- **Setup:** Sentry SDK integrated in Next.js
- **Alerts:** Critical errors trigger notifications

### Performance Monitoring
- **Web Vitals:** Core Web Vitals monitoring
- **Database:** Query performance logs
- **API:** Response time tracking

### Logging
- **Application Logs:** Vercel logs dashboard
- **Database Logs:** Supabase query logs
- **Integration:** Structured logging with JSON

## Database Management

### Backups
- **Frequency:** Daily automated backups
- **Retention:** 30 days
- **Testing:** Weekly backup restore testing

### Migrations
- **Tool:** Supabase migrations CLI
- **Version Control:** Migrations tracked in Git
- **Testing:** Run migrations on staging first

```bash
# Create migration
supabase migration new add_feature

# Apply migration
supabase migration up
```

## Scaling Strategy

### Database Scaling
- Monitor connection counts
- Use connection pooling (PgBouncer)
- Implement read replicas for high-traffic queries

### Application Scaling
- Vercel auto-scales serverless functions
- Monitor function execution time
- Optimize code for cold starts

### Caching Strategy
- Redis for session storage
- CDN for static assets
- Database query caching

## Troubleshooting

### Common Issues

**High Database Latency**
- Check query logs
- Add database indexes
- Optimize slow queries

**Failed Deployments**
- Check GitHub Actions logs
- Review build output
- Verify environment variables

**Production Errors**
- Check Sentry dashboard
- Review application logs
- Roll back if necessary

## Disaster Recovery

### Backup Restoration
1. Identify backup date needed
2. Restore Supabase backup
3. Verify data integrity
4. Restart application

### Rollback Procedure
```bash
# Revert to previous deployment
git revert <commit-hash>
git push origin main
```

## Security

### SSL/TLS
- HTTPS enforced
- TLS 1.2+ required
- Certificate auto-renewal

### Access Control
- Environment variables secured
- GitHub branch protection
- Deploy key management

### Regular Updates
- Dependencies updated monthly
- Security patches applied immediately
- Annual penetration testing