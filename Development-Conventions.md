# Development Conventions

Queste sono le convenzioni standard che tutti i developer di CrowdUp devono seguire per mantenere un codebase coerente e organizzato.

## Git Workflow

### Branch Naming Convention

I nomi dei branch devono seguire il formato: `type/scope/description`

#### Tipi di Branch

- **feature/** - Nuove funzionalità
  ```
  feature/auth-google-oauth
  feature/post-creation-form
  feature/company-verification
  ```

- **bugfix/** - Correzione di bug
  ```
  bugfix/trending-hardcoded-data
  bugfix/localStorage-vulnerability
  bugfix/image-upload-validation
  ```

- **hotfix/** - Fix urgenti in produzione
  ```
  hotfix/critical-security-patch
  hotfix/database-connection-issue
  ```

- **docs/** - Documentazione e wiki
  ```
  docs/setup-instructions
  docs/api-endpoints
  docs/deployment-guide
  ```

- **refactor/** - Miglioramenti al codice senza nuove funzionalità
  ```
  refactor/auth-context
  refactor/api-routes-organization
  refactor/component-structure
  ```

- **chore/** - Manutenzione, dipendenze, configurazione
  ```
  chore/update-dependencies
  chore/eslint-configuration
  chore/github-actions-setup
  ```

#### Regole
- Usare lowercase
- Separare le parole con hyphen (-)
- Essere descrittivi ma concisi (max 50 caratteri)
- Non usare numeri direttamente, usare il numero dell'issue

### Commit Message Format

Seguire il formato Conventional Commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

#### Tipi di Commit

- **feat** - Nuova funzionalità
  ```
  feat(auth): add Google OAuth integration
  ```

- **fix** - Correzione di bug
  ```
  fix(trending): replace hardcoded data with database queries
  ```

- **docs** - Aggiornamenti documentazione
  ```
  docs(setup): add environment variables section
  ```

- **style** - Formattazione, semicoloni, etc. (no logic changes)
  ```
  style(components): format PostCard spacing
  ```

- **refactor** - Refactoring del codice
  ```
  refactor(auth-context): simplify token validation
  ```

- **perf** - Miglioramenti di performance
  ```
  perf(database): add indexes to posts table
  ```

- **test** - Aggiunta o modifica di test
  ```
  test(auth): add login flow tests
  ```

- **chore** - Manutenzione
  ```
  chore(deps): upgrade Next.js to 15.4.10
  ```

#### Esempi Completi

```
feat(auth): implement localStorage security fix (#36)

Remove user object from localStorage and implement async 
fetching from database. Replace with httpOnly cookies for
token storage to prevent XSS vulnerabilities.

Fixes #36
```

```
fix(trending): replace hardcoded data with database queries (#14)

Implement getTrendingPosts and getTrendingCompanies functions.
Add real-time ranking based on votes, comments, and recency.

Closes #14
```

## Pull Request Conventions

### PR Title Format

```
[type] Brief description (#issue-number)
```

Esempi:
- `[Feature] Add Google OAuth integration (#5)`
- `[Bugfix] Fix localStorage XSS vulnerability (#36)`
- `[Docs] Add API documentation (#21)`

### PR Description Template

```markdown
## Description
Breve descrizione dei cambiamenti

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Breaking change
- [ ] Documentation update

## Related Issues
Closes #123

## How to Test
Spiegare come testare i cambiamenti

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No new warnings
```

## Code Style Conventions

### TypeScript
- Usare `const` per default, `let` se necessario, non usare `var`
- Scrivere type annotations per function parameters e return values
- Usare interfaces per definire object shapes
- Abilitare strict mode in `tsconfig.json`

```typescript
// ✅ Corretto
interface User {
  id: string;
  name: string;
  email: string;
}

const getUserById = (id: string): Promise<User> => {
  // implementation
};

// ❌ Sbagliato
const user = { id: '123' };
function getUser(id) {
  // no types
}
```

### React Components
- Usare functional components con hooks
- Naming: `PascalCase` per components, `camelCase` per utilities
- Destructure props
- Memoizzare components quando necessario

```typescript
// ✅ Corretto
interface PostCardProps {
  id: string;
  title: string;
  onVote: (id: string) => void;
}

const PostCard: React.FC<PostCardProps> = ({ id, title, onVote }) => {
  return <div onClick={() => onVote(id)}>{title}</div>;
};

export default memo(PostCard);
```

### Naming Conventions

- **File names**: `kebab-case` per components, `camelCase` per utilities
- **Folders**: `kebab-case`
- **Functions**: `camelCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Classes/Interfaces**: `PascalCase`
- **Database columns**: `snake_case`

```
src/
  components/
    post-card.tsx
    user-profile.tsx
  hooks/
    useAuth.ts
    usePosts.ts
  lib/
    api-client.ts
    format-date.ts
  constants/
    API_ENDPOINTS.ts
    VALIDATION_RULES.ts
```

## Testing Conventions

- Creare test file nello stesso livello del component/function
- Naming: `fileName.test.ts` oppure `__tests__/fileName.ts`
- Coverage target: 70%+
- Testare behavior, non implementazione

```typescript
// ✅ Corretto
describe('PostCard', () => {
  it('should call onVote when clicked', () => {
    const onVote = jest.fn();
    render(<PostCard id="123" title="Test" onVote={onVote} />);
    fireEvent.click(screen.getByText('Test'));
    expect(onVote).toHaveBeenCalledWith('123');
  });
});
```

## Documentation Conventions

- Documentare funzioni pubbliche con JSDoc
- Aggiungere commenti per logica complessa
- Mantenere README e wiki aggiornati
- Aggiungere examples di utilizzo

```typescript
/**
 * Fetches trending posts from the database
 * @param limit - Maximum number of posts to return (default: 10)
 * @param timeWindow - Time window in hours (default: 24)
 * @returns Promise of trending posts array
 */
const getTrendingPosts = async (
  limit: number = 10,
  timeWindow: number = 24
): Promise<Post[]> => {
  // implementation
};
```

## Review Checklist

Prima di aprire una PR, assicurarsi che:

- [ ] Branch creato da `main` e aggiornato
- [ ] Commit messages seguono le convenzioni
- [ ] Nessun console.log o debug code
- [ ] Type errors risolti
- [ ] Linting passa (`npm run lint`)
- [ ] Tests passano (`npm run test`)
- [ ] Build passa (`npm run build`)
- [ ] Documentazione aggiornata se necessario
- [ ] Non ci sono conflitti con `main`

## Tools Configuration

### ESLint
- Configuration in `.eslintrc.mjs`
- Run: `npm run lint`

### TypeScript
- Configuration in `tsconfig.json`
- Strict mode abilitato

### Prettier
- Configuration in `.prettierrc`
- Format: `npm run format`

### Git Hooks (Husky)
- Pre-commit: Lint staging files
- Pre-push: Run tests

## Questions?

For questions or clarifications about these conventions, open an issue or discuss in the team chat.