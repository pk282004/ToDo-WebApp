# Todo Master - Angular 19 Todo Application

A production-ready Todo application built with Angular 19, NgRx state management, and pure CSS styling.

## Features

✅ **Complete CRUD Operations** - Create, read, update, and delete todos
✅ **NgRx State Management** - Entity adapter, actions, reducers, effects, and selectors
✅ **Filtering** - Filter todos by status (All, Pending, Completed)
✅ **Undo Delete** - Restore deleted todos with the undo functionality
✅ **Priority Levels** - Assign priority (Low, Medium, High) to todos
✅ **Due Dates** - Set and track due dates for todos
✅ **Detail View** - Click on a todo to see full details in the sidebar
✅ **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
✅ **LocalStorage Persistence** - All data is automatically saved to browser storage
✅ **Modern UI** - Clean, intuitive interface with smooth animations
✅ **Accessibility** - Keyboard navigation and ARIA labels

## Project Structure

```
src/
├── app/
│   ├── core/
│   │   └── services/
│   │       └── storage.service.ts          # LocalStorage management
│   ├── features/
│   │   └── todos/
│   │       ├── components/
│   │       │   ├── todo-form/              # Add new todos
│   │       │   ├── todo-list/              # Display todos
│   │       │   ├── todo-item/              # Individual todo
│   │       │   ├── todo-filter/            # Filter controls
│   │       │   ├── todo-detail/            # Detail sidebar
│   │       │   └── deleted-todos/          # Undo deleted todos
│   │       ├── containers/
│   │       │   └── todos-container.ts      # Main container
│   │       ├── services/
│   │       │   └── todos.service.ts        # Todo API service
│   │       └── todos.module.ts             # Feature module
│   ├── models/
│   │   └── todo.model.ts                   # Todo interfaces
│   ├── shared/
│   │   └── components/
│   │       └── priority-badge/             # Priority display
│   ├── store/
│   │   └── todos/
│   │       ├── todos.actions.ts            # NgRx actions
│   │       ├── todos.reducer.ts            # State reducer
│   │       ├── todos.effects.ts            # Side effects
│   │       ├── todos.selectors.ts          # State selectors
│   │       └── todos.state.ts              # Initial state
│   ├── app.component.ts
│   ├── app.routes.ts
│   └── app.config.ts
├── main.ts
├── styles.css
└── index.html
```

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd my-todo
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm start
   ```

4. **Build for production**
   ```bash
   npm run build
   ```

## Usage

### Adding a Todo
1. Fill in the "Add New Todo" form with:
   - **Title** (required, min 3 characters)
   - **Description** (optional)
   - **Priority** (Low, Medium, High)
   - **Due Date** (optional)
2. Click "Add Todo" button

### Managing Todos
- **Complete**: Check the checkbox to mark as complete
- **View Details**: Click on a todo to view full details in the sidebar
- **Delete**: Click the delete button (trash icon) and confirm
- **Restore**: Expand the "Deleted Items" section and click "Undo"

### Filtering
Use the filter buttons at the top to view:
- **All**: All todos
- **Pending**: Only incomplete todos
- **Completed**: Only completed todos

## State Management with NgRx

### Actions
- `loadTodos` - Load all todos from storage
- `addTodo` - Create a new todo
- `updateTodo` - Update an existing todo
- `deleteTodo` - Delete a todo
- `restoreDeletedTodo` - Restore a deleted todo
- `setFilter` - Change the filter
- `selectTodo` - Select a todo for detail view

### Selectors
- `selectAllTodos` - All todos
- `selectFilteredTodos` - Filtered todos based on current filter
- `selectSelectedTodo` - Currently selected todo
- `selectDeletedTodos` - Recently deleted todos
- `selectCompletedCount` - Count of completed todos
- `selectPendingCount` - Count of pending todos

### Effects
- **loadTodos$** - Loads todos from service with delay simulation
- **addTodo$** - Persists new todo to storage
- **updateTodo$** - Persists updates to storage
- **deleteTodo$** - Removes todo and stores in deleted list
- **restoreDeletedTodo$** - Restores deleted todo
- **persistTodos$** - Auto-persists state changes

## LocalStorage Schema

```javascript
// Stored todos
{
  id: string,
  title: string,
  description: string,
  status: 'pending' | 'completed' | 'archived',
  priority: 'low' | 'medium' | 'high',
  createdAt: Date,
  updatedAt: Date,
  dueDate?: Date
}

// Application state
{
  ids: string[],
  entities: { [id: string]: Todo },
  selectedTodoId: string | null,
  filter: 'all' | 'pending' | 'completed',
  deletedTodos: Todo[],
  loading: boolean,
  error: string | null
}
```

## Styling

The application uses **pure CSS** with:
- CSS Grid and Flexbox for layouts
- CSS variables for theming
- Gradient backgrounds
- Smooth transitions and animations
- Mobile-first responsive design
- Accessibility-friendly focus states

### Color Scheme
- **Primary Gradient**: #667eea → #764ba2
- **High Priority**: #dc3545 (Red)
- **Medium Priority**: #ff9800 (Orange)
- **Low Priority**: #28a745 (Green)

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Entity adapter for efficient state normalization
- Memoized selectors for performance
- OnPush change detection strategy ready
- Lazy-loaded feature modules
- LocalStorage for instant data access

## Development

### Available Commands

```bash
# Start development server
npm start

# Build for production
npm run build

# Run tests
npm test

# Watch for changes
npm run watch
```

### Code Structure Guidelines

- **Components**: Presentational, no business logic
- **Containers**: Smart components connected to store
- **Services**: Handle API calls and data operations
- **Store**: Centralized state management
- **Models**: TypeScript interfaces for type safety

## Features in Detail

### Todo Status
- **Pending**: New todos are created as pending
- **Completed**: User can toggle completion
- **Archived**: System state for future use

### Priority System
- **High**: Urgent tasks (red badge)
- **Medium**: Normal tasks (orange badge)
- **Low**: Low priority tasks (green badge)

### Due Date Tracking
- Shows remaining days until due date
- Color-coded: Green (normal), Orange (due soon), Red (overdue)

### Undo Delete
- Last 5 deleted todos are stored
- Users can restore any deleted todo
- Restored todo maintains original properties

## Future Enhancements

- [ ] Task categories/tags
- [ ] Recurring todos
- [ ] Reminders/notifications
- [ ] Collaborative features
- [ ] Dark mode
- [ ] Export/Import functionality
- [ ] Advanced search and sorting
- [ ] User authentication

## License

MIT

## Support

For issues and feature requests, please create an issue in the repository.
