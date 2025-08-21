#Danii's Password Checker

import re
from dataclasses import dataclass

# Rules for what makes a password strong
@dataclass
class PasswordRules:
    min_length: int = 8          # Password must be at least this long
    need_uppercase: bool = True  # Needs capital letters (A-Z)
    need_lowercase: bool = True  # Needs small letters (a-z)
    need_numbers: bool = True    # Needs numbers (0-9)
    need_symbols: bool = True    # Needs special characters
    allowed_symbols: str = "!@#$%^&*()" # Which symbols are allowed

# Checks if password is strong
class PasswordChecker:
    def __init__(self, rules: PasswordRules):
        self.rules = rules
    
    def check_password(self, password: str) -> dict:
        # Check each requirement
        results = {
            'is_long_enough': len(password) >= self.rules.min_length,
            'has_uppercase': bool(re.search(r'[A-Z]', password)) if self.rules.need_uppercase else True,
            'has_lowercase': bool(re.search(r'[a-z]', password)) if self.rules.need_lowercase else True,
            'has_numbers': bool(re.search(r'\d', password)) if self.rules.need_numbers else True,
            'has_symbols': bool(re.search(f'[{re.escape(self.rules.allowed_symbols)}]', password)) 
                         if self.rules.need_symbols else True
        }
        
        # Calculate total score
        results['total_score'] = sum([
            results['is_long_enough'],
            results['has_uppercase'], 
            results['has_lowercase'],
            results['has_numbers'],
            results['has_symbols']
        ])
        
        return results

# How to use it
if __name__ == "__main__":
    # Set your password rules
    my_rules = PasswordRules(min_length=8)
    
    # Create checker
    checker = PasswordChecker(my_rules)
    
    # Test a password
    test_password = "SecurePass123!"
    result = checker.check_password(test_password)
    
    # Show results
    print(f"Password Score: {result['total_score']}/5")
    
    # Test your own password
    your_password = input("\nTest your password: ")
    your_result = checker.check_password(your_password)
    
    print(f"\nYour password score: {your_result['total_score']}/5")
    print("Details:")
    print(f"✓ Long enough: {your_result['is_long_enough']}")
    print(f"✓ Has uppercase: {your_result['has_uppercase']}")
    print(f"✓ Has lowercase: {your_result['has_lowercase']}")
    print(f"✓ Has numbers: {your_result['has_numbers']}")
    print(f"✓ Has symbols: {your_result['has_symbols']}")
