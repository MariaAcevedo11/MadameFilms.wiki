# Programming Style Guide

## Prettier & ESLint
 
The project uses Prettier and ESLint as its primary tools for code formatting and quality control across the backend codebase. Together, they ensure that all TypeScript files remain clean, consistent, and free of common issues — regardless of who wrote them.
 
Prettier handles the cosmetic side of the code: indentation, quote style, semicolons, and line length are all formatted automatically. ESLint goes deeper, flagging errors, anti-patterns, and quality concerns before they make it into the codebase.
 
## Configuration
 
Both tools are pre-configured in the `backend/` directory:
 
- `.prettierrc.json` — defines formatting rules: single quotes, semicolons, and a print width of 100 characters.
- `eslint.config.ts` — sets up linting rules with support for TypeScript and Prettier compatibility.
## Installation
 
All dependencies are already declared in the project. To install use:
 
```bash
cd backend
npm install
```
 
## Usage
 
### Format code with Prettier
 
Applies formatting rules to all files inside `src/`:
 
```bash
cd backend
npm run format
```
 
### Lint with ESLint
 
Analyzes and auto-fixes (where possible) all files in `src/`, `apps/`, and `libs/`:
 
```bash
cd backend
npm run lint:eslint
```
 
## When to run them
 
- **Before committing changes** — `npm run format` + `npm run lint:eslint`
- **Working in a team** — Run both to unify code style across contributors.


# Backend Programming Rules

These rules are mandatory and apply across the entire backend codebase.
 
## Essential Rules
 
- **Typed Functions**: All methods and functions must define parameter types and return types. No implicit `any`. `undefined` and `null` can be used.
- **File Naming**: All files must follow the pattern `model.type.ts` (e.g., `movies.service.ts`, `auth.controller.ts`, `user.module.ts`).
- **Module Coverage**: Every model must have a controller, a service, and a module.
- **Author Header**: Every file must include an author comment at the top (e.g., `// Author: María Acevedo`).
- **Imports**: All imports must be alphabetically ordered and separated into at least two groups: external imports first, then internal imports. Each group must be labeled with a comment.

---

## Controllers
 
Controllers handle incoming HTTP requests and delegate logic to services. They must not contain business logic.
 
- **Decorator**: Every controller must use the `@Controller('route')` decorator.
- **Constructor Injection**: Services must be injected through the constructor using `private readonly`.
- **DTOs**: Every endpoint that receives a body must use a DTO with `@Body()`.
- **Return Types**: All methods must declare an explicit return type.
- **Guards**: Use `@UseGuards(AuthGuard('jwt'))` for protected endpoints. Guards must not be defined inline — use dedicated guard files.

```typescript
@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}
 
  @Post('login')
  login(@Body() dto: LoginDto): Promise<{ access_token: string }> {
    return this.authService.login(dto);
  }
}
```

---

## Services
 
Services encapsulate all business logic and interact directly with repositories. They are the only layer that accesses the database.
 
- **Injectable**: Every service must use the `@Injectable()` decorator.
- **Repository Pattern**: Services connect to the database through TypeORM repositories injected with `@InjectRepository()`.
- **No Direct DB Access in Controllers**: Controllers must never interact with repositories directly — only through services.
- **HTTP Exceptions**: Use NestJS HTTP exceptions (`NotFoundException`, `ConflictException`, etc.) to handle error cases. Never throw generic JavaScript errors.
- **Return Types**: All methods must declare explicit return types using entity types or primitives.
```typescript
@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private usersRepository: Repository<User>,
  ) {}
 
  findAll(): Promise<User[]> {
    return this.usersRepository.find();
  }
}
```

---

## Modules
 
Modules define the boundaries of each feature and wire together controllers, services, and entities.
 
- **One Module per Feature**: Each domain (e.g., `users`, `movies`, `auth`) must have its own module file.
- **Decorator**: Every module must use the `@Module()` decorator.
- **Entity Registration**: Entities must be registered in their feature module using `TypeOrmModule.forFeature([Entity])`.
- **Exports**: If a service is used in another module, it must be listed in `exports`.
---
 
## Entities
 
Entities represent database tables and define the data structure using TypeORM decorators.
 
- **Decorator**: Every entity must use the `@Entity()` decorator.
- **Primary Key**: Use `@PrimaryGeneratedColumn()` for auto-incremented IDs.
- **Explicit Column Types**: Every column must declare its type explicitly using `@Column({ type: '...' })`.
- **Dates**: Use `@CreateDateColumn()` for creation timestamps — do not use a plain `@Column()` for dates that are auto-generated.
- **Relations**: Define relations with `@ManyToOne`, `@OneToMany`, etc. Use `@JoinColumn` and `@RelationId` to expose the foreign key as a scalar value.
- **Cascade Deletes**: Set `onDelete: 'CASCADE'` on `@ManyToOne` relations where child records should be removed with the parent.
```typescript
@Entity()
export class Movie {
  @PrimaryGeneratedColumn()
  id: number;
 
  @Column({ type: 'text' })
  title: string;
 
  @CreateDateColumn()
  releaseDate: Date;
 
  @ManyToOne(() => Actress, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'actressId' })
  actress: Actress;
 
  @RelationId((movie: Movie) => movie.actress)
  actressId: number;
}
```
 
---

## DTOs
 
DTOs describe the shape of data received from requests. They are the contract between the client and the API.
 
- **One DTO per Operation**: Each operation (create, update, login, register) must have its own DTO file inside a `dto/` folder within the feature module.
- **Update DTOs**: Update DTOs must extend `PartialType(CreateXDto)` from `@nestjs/mapped-types` — never redefine fields manually.
- **No Generated Fields**: DTOs must not include fields that are generated by the database or the service (e.g., auto-incremented `id`, `createdAt`).
- **Validation**: Use `class-validator` decorators to validate all incoming fields. Never accept raw unvalidated data.
```typescript
// create-movie.dto.ts
export class CreateMovieDto {
  title: string;
  description: string;
  genre: string;
  actressId: number;
}
 
// update-movie.dto.ts
import { PartialType } from '@nestjs/mapped-types';
import { CreateMovieDto } from './create-movie.dto';
 
export class UpdateMovieDto extends PartialType(CreateMovieDto) {}
```

---

## Views

Although backend has nothing to do with frontend directly, it affects the way we call and name the variables and frontend issues.

### Reactive Variables
 
Declare reactive variables at the top of `<script setup>`, grouped and labeled by purpose with comments. The expected order is:
 
1. Reactive variables (`ref`, `computed`)
2. Selectors (data loaded for dropdowns or lists)
3. Forms
4. Functions
5. `onMounted`
```typescript
// Reactive variables
const successMessage = ref('');
 
// Selectors
const selectedMovieId = ref<number | ''>('');
const selectorMovies = ref<MovieInterface[] | null>(null);
 
// Forms
const form = ref<CreateReviewDTO>({ ... });
```
 
### Data Fetching
 
- All data fetching must go through services. Views must never call repositories or stores directly.
- Initial data fetching must be placed inside `onMounted`. Label it with a comment.
- Wrap all `onMounted` logic in a `try/catch` and log errors with `console.error`.
```typescript
//On Mounted
onMounted(async () => {
  try {
    selectorMovies.value = await MovieService.getMovies();
  } catch (error) {
    console.error(error);
  }
});
```
 
---

### Forms
 
- Form state must be declared as a typed `ref` using the corresponding DTO type.
- Every form must have a `submitForm` function and a `resetForm` function.
- String fields must be trimmed before submission (`value.trim()`).
- Bind forms in the template using `@submit.prevent="submitForm"`.
- Show a success message via a reactive `ref<string>` after a successful submission.

# Architecture Diagrams

## Simplified Diagram (Client – Frontend – Backend)
 <img width="827" height="232" alt="image" src="https://github.com/user-attachments/assets/c8971d83-c9f9-47b9-a9e1-abd24774fcd2"/>

## Frontend SPA Architecture
 <img width="892" height="502" alt="image" src="https://github.com/user-attachments/assets/18694a27-447b-49cb-b7b2-37bd9b2bec5d"/>

## Backend API REST Architecture
 <img width="1571" height="622" alt="image" src="https://github.com/user-attachments/assets/0c2869ce-ba14-4fbf-b98b-4289b773d8f5"/>