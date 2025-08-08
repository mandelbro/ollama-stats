# Phase 1: Foundation Implementation Tasks

## Summary (tasks-1.md)

- **Tasks in this file**: 4
- **Task IDs**: 001 - 004
- **Phase**: Foundation Implementation
- **Status**: Not Started

### Phase 1 Description
Foundation phase focuses on creating the core infrastructure for OllamaStats CLI tool. This includes project setup, TypeScript configuration, core data structures, ollama command execution, output parsing, and comprehensive test coverage. By the end of this phase, we'll have a working CLI that can reliably execute and parse `ollama ps` commands.

---

## Tasks

### Task ID: 001

- **Title**: Project Structure and TypeScript Setup
- **File**: package.json, tsconfig.json, src/index.ts
- **Complete**: [ ]

#### Prompt:

```markdown
**Objective:** Initialize the OllamaStats project with proper TypeScript configuration, dependency management, and basic project structure.

**Files to Create/Modify:**
- package.json (main project configuration)
- tsconfig.json (TypeScript configuration)
- src/index.ts (main entry point)
- .gitignore (exclude node_modules, build artifacts)
- jest.config.js (testing configuration)

**User Story Context:** As a developer, I need a properly configured Node.js project so I can build the OllamaStats CLI tool with TypeScript and proper tooling support.

**Prerequisite Requirements:**
1. Follow the Testing-Driven Development Strategy
2. Use TypeScript for type safety and development experience
3. Set up Jest testing framework
4. Configure development tooling (ESLint, Prettier)

**Detailed Instructions:**

1. **Initialize package.json** with:
   - Name: "ollama-stats"
   - Version: "0.1.0"
   - Description: "Real-time Ollama resource monitor with CLI interface"
   - Main entry: "dist/index.js"
   - Bin entry: "ollama-stats" pointing to CLI executable
   - Scripts for build, test, dev, lint
   - Dependencies: ink@^4.0.0, chalk@^5.0.0, commander@^9.0.0
   - DevDependencies: typescript, @types/node, jest, @types/jest, ts-jest, eslint, prettier

2. **Configure tsconfig.json** with:
   - Target: ES2020
   - Module: CommonJS
   - Strict mode enabled
   - Source maps for debugging
   - Output directory: "dist"
   - Include: "src/**/*"
   - Exclude: "node_modules", "dist", "**/*.test.ts"

3. **Create basic src/index.ts** with:
   - Main CLI entry point
   - Basic argument parsing setup
   - Error handling wrapper
   - Export main function for testing

4. **Configure Jest** with:
   - TypeScript support via ts-jest
   - Test file patterns: **/*.test.ts
   - Coverage configuration
   - Setup files if needed

5. **Create .gitignore** excluding:
   - node_modules/
   - dist/
   - coverage/
   - *.log
   - .env files

**Acceptance Criteria:**
- [ ] package.json properly configured with all dependencies
- [ ] TypeScript compiles without errors (npm run build)
- [ ] Jest test runner configured and working (npm test)
- [ ] Basic CLI entry point exists and is executable
- [ ] All linting passes (npm run lint)
- [ ] Project follows File and Context Optimization guidelines
- [ ] Git repository initialized with proper .gitignore

**Testing Requirements:**
- Create basic test for main entry point functionality
- Verify TypeScript compilation works
- Test CLI executable can be invoked
```

---

### Task ID: 002

- **Title**: Core Data Structures and Interfaces
- **File**: src/types/index.ts, src/types/ollama.ts
- **Complete**: [ ]

#### Prompt:

```markdown
**Objective:** Define TypeScript interfaces and types for Ollama data structures that will be used throughout the application.

**Files to Create/Modify:**
- src/types/index.ts (main type exports)
- src/types/ollama.ts (Ollama-specific types)
- src/types/stats.ts (statistics and monitoring types)

**User Story Context:** As a developer, I need well-defined TypeScript interfaces so I can ensure type safety when working with Ollama data and statistics throughout the application.

**Prerequisite Requirements:**
1. Complete Task 001 (Project setup)
2. Follow TypeScript best practices for interface design
3. Create comprehensive types based on discovery document specifications
4. Include JSDoc documentation for all public interfaces

**Detailed Instructions:**

1. **Create src/types/ollama.ts** with:
   \```typescript
   // Based on `ollama ps` output format
   export interface OllamaModel {
     name: string;          // Model name (e.g., "llama2:latest")
     id: string;            // Model ID hash
     size: string;          // Memory size (e.g., "4.1 GB")
     processor: string;     // Processor type (e.g., "100% GPU")
     until: string;         // Time until unload (e.g., "4 minutes from now")
   }

   export interface OllamaProcessInfo {
     models: OllamaModel[];
     timestamp: Date;
     rawOutput: string;     // Original command output for debugging
   }
   \```

2. **Create src/types/stats.ts** with:
   \```typescript
   export interface ResourceStats {
     totalMemory: number;      // Total memory in MB
     activeModels: number;     // Count of active models
     timestamp: Date;
   }

   export interface OllamaStats extends ResourceStats {
     models: OllamaModel[];
     processingTime: number;   // Time taken to gather stats (ms)
   }

   export interface HistoricalStats {
     entries: OllamaStats[];
     startTime: Date;
     endTime: Date;
     averageMemory: number;
     peakMemory: number;
   }
   \```

3. **Create src/types/index.ts** with:
   - Re-export all types from ollama.ts and stats.ts
   - Add utility types for CLI options and configuration
   - Include error types for different failure scenarios

4. **Add CLI-specific types**:
   \```typescript
   export interface CLIOptions {
     refreshRate: number;      // Refresh interval in milliseconds
     historySize: number;      // Number of historical entries to keep
     outputFormat: 'table' | 'json' | 'csv';
     verbose: boolean;
   }

   export interface ParseError extends Error {
     rawOutput: string;
     parseAttempted: string;
   }
   \```

**Acceptance Criteria:**
- [ ] All interfaces properly typed with JSDoc comments
- [ ] Types match the data structures defined in discovery document
- [ ] Interfaces support extensibility for future features
- [ ] Export structure allows clean imports throughout codebase
- [ ] No TypeScript compilation errors
- [ ] Types follow naming conventions (PascalCase for interfaces)
- [ ] All files comply with File and Context Optimization guidelines

**Testing Requirements:**
- Create type validation tests using TypeScript assertion functions
- Test that interfaces match expected ollama ps output structure
- Verify all exports are accessible and properly typed
```

---

### Task ID: 003

- **Title**: Ollama Command Execution Module
- **File**: src/ollama/executor.ts
- **Complete**: [ ]

#### Prompt:

```markdown
**Objective:** Create a robust module for executing the `ollama ps` command with proper error handling, validation, and cross-platform compatibility.

**File to Create/Modify:** src/ollama/executor.ts

**User Story Context:** As the monitoring system, I need to reliably execute `ollama ps` commands and handle various failure scenarios so that the CLI tool works consistently across different environments.

**Prerequisite Requirements:**
1. Complete Task 002 (Core Data Structures)
2. Follow async/await patterns for command execution
3. Implement proper error handling for command failures
4. Add cross-platform path resolution
5. Include timeout handling for unresponsive commands

**Detailed Instructions:**

1. **Create OllamaExecutor class** with:
   \```typescript
   import { exec } from 'child_process';
   import { promisify } from 'util';
   import { OllamaProcessInfo, ParseError } from '../types';

   const execAsync = promisify(exec);

   export class OllamaExecutor {
     private readonly command = 'ollama';
     private readonly timeout: number;

     constructor(timeoutMs: number = 5000) {
       this.timeout = timeoutMs;
     }

     async executePs(): Promise<OllamaProcessInfo>;
     async validateOllamaInstallation(): Promise<boolean>;
     private buildCommand(): string;
     private handleExecutionError(error: any): never;
   }
   \```

2. **Implement executePs method** with:
   - Execute `ollama ps` command with timeout
   - Capture both stdout and stderr
   - Return structured OllamaProcessInfo object
   - Handle command not found errors gracefully
   - Include timing information for performance monitoring

3. **Add validateOllamaInstallation method** that:
   - Checks if ollama command is available in PATH
   - Verifies ollama service is running
   - Returns boolean indicating readiness
   - Provides helpful error messages for troubleshooting

4. **Implement error handling** for:
   - Command not found (ollama not installed)
   - Permission denied errors
   - Timeout scenarios
   - Network connectivity issues (if ollama service is remote)
   - Unexpected command output format

5. **Add cross-platform support** for:
   - Windows PATH resolution
   - macOS binary location detection
   - Linux distribution variations
   - Environment variable handling

6. **Include performance monitoring**:
   - Track command execution time
   - Log slow executions (>1000ms)
   - Provide timing statistics for debugging

**Acceptance Criteria:**
- [ ] Successfully executes `ollama ps` on available systems
- [ ] Handles all identified error scenarios gracefully
- [ ] Returns properly typed OllamaProcessInfo objects
- [ ] Validates ollama installation before attempting execution
- [ ] Cross-platform compatibility (Windows/macOS/Linux)
- [ ] Execution timeout prevents hanging
- [ ] Comprehensive error messages for troubleshooting
- [ ] Performance timing included in results
- [ ] All methods properly documented with JSDoc
- [ ] File complies with File and Context Optimization guidelines

**Testing Requirements:**
- Write unit tests for successful command execution
- Mock child_process.exec for testing without ollama dependency
- Test error scenarios (command not found, timeout, invalid output)
- Test cross-platform path resolution
- Verify timeout handling works correctly
- Test installation validation logic
```

---

### Task ID: 004

- **Title**: Ollama Output Parser
- **File**: src/ollama/parser.ts
- **Complete**: [ ]

#### Prompt:

```markdown
**Objective:** Create a robust parser that converts raw `ollama ps` output into structured TypeScript objects with comprehensive error handling and validation.

**File to Create/Modify:** src/ollama/parser.ts

**User Story Context:** As the monitoring system, I need to parse the text output from `ollama ps` into structured data so that the CLI can display and analyze Ollama model information programmatically.

**Prerequisite Requirements:**
1. Complete Task 002 (Core Data Structures) and Task 003 (Command Executor)
2. Handle multiple output formats from different ollama versions
3. Implement graceful degradation for parsing failures
4. Add comprehensive validation of parsed data
5. Support both empty and populated ollama ps output

**Detailed Instructions:**

1. **Create OllamaParser class** with:
   \```typescript
   import { OllamaModel, OllamaStats, ParseError } from '../types';

   export class OllamaParser {
     parsePs(rawOutput: string, timestamp: Date): OllamaStats;
     private parseModelLine(line: string): OllamaModel | null;
     private extractMemorySize(sizeStr: string): number;
     private validateParsedModel(model: Partial<OllamaModel>): OllamaModel;
     private calculateTotalMemory(models: OllamaModel[]): number;
   }
   \```

2. **Implement parsePs method** that:
   - Splits raw output into lines
   - Identifies header row vs data rows
   - Handles empty output (no models running)
   - Parses each model line into OllamaModel objects
   - Calculates aggregate statistics (total memory, active models)
   - Returns complete OllamaStats object

3. **Create parseModelLine method** that:
   - Uses regex to extract fields from ollama ps output format
   - Handles variations in column spacing and formatting
   - Validates required fields are present
   - Returns null for invalid/header lines
   - Provides detailed error context for debugging

4. **Add memory parsing logic**:
   - Convert size strings ("4.1 GB", "512 MB") to standardized MB numbers
   - Handle different unit formats (GB, MB, KB)
   - Support decimal values and rounding
   - Validate memory values are reasonable (>0, <system limits)

5. **Implement validation methods**:
   - Ensure all required OllamaModel fields are present
   - Validate field formats (IDs, names, timestamps)
   - Check for reasonable value ranges
   - Provide specific error messages for validation failures

6. **Add format detection and adaptation**:
   - Detect ollama version differences in output format
   - Support backward compatibility with older versions
   - Handle potential future format changes gracefully
   - Log format variations for monitoring

7. **Include comprehensive error handling**:
   - Create specific ParseError types for different failure modes
   - Preserve original output for debugging
   - Include context about where parsing failed
   - Support partial parsing (extract what's possible)

**Acceptance Criteria:**
- [ ] Successfully parses standard `ollama ps` output into OllamaStats
- [ ] Handles empty output (no models running) correctly
- [ ] Converts memory sizes to consistent MB format
- [ ] Validates all parsed data for correctness
- [ ] Provides detailed error messages for parsing failures
- [ ] Supports multiple ollama output format variations
- [ ] Includes comprehensive JSDoc documentation
- [ ] Maintains performance with large model lists
- [ ] Preserves original output for debugging purposes
- [ ] File complies with File and Context Optimization guidelines

**Testing Requirements:**
- Create test fixtures with real ollama ps output samples
- Test parsing with empty output (no models)
- Test parsing with single and multiple models
- Test memory size conversion for various units (GB, MB, KB)
- Test error handling for malformed output
- Test validation logic for invalid model data
- Mock different ollama version output formats
- Performance test with large model lists
- Verify all error cases throw appropriate ParseError types
```

---
