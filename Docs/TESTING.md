# Project — Testing Guide

## 1. Type Check (run after every change)
```bash
npx tsc --noEmit
```
No output = all good.

## 2. Dev Server
```bash
[startCmd]   # → http://localhost:3000
```

## 3. Visual Verification
1. Start dev server
2. Check browser console for errors
3. Test the golden path
4. Test edge cases

## 4. Interaction Tests
- [Key user flow 1]
- [Key user flow 2]

## 5. Checklist before done
- [ ] TypeScript: no errors
- [ ] No console errors
- [ ] Core user flows work
- [ ] No regressions in existing features
