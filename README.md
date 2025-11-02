class DFAStringChecker:
    # DFA states
    Q0 = 0  # Start state
    Q1 = 1  # Intermediate state  
    Q2 = 2  # Accept state
    
    @staticmethod
    def is_valid_binary_string(input_str):
        """Check if the string contains only 0s and 1s"""
        return all(char in '01' for char in input_str)
    
    @staticmethod
    def transition(current_state, char):
        """DFA transition function"""
        if current_state == DFAStringChecker.Q0:
            return DFAStringChecker.Q1 if char == '0' else DFAStringChecker.Q0
        elif current_state == DFAStringChecker.Q1:
            return DFAStringChecker.Q2 if char == '1' else DFAStringChecker.Q1
        elif current_state == DFAStringChecker.Q2:
            return DFAStringChecker.Q1 if char == '0' else DFAStringChecker.Q0
    
    @staticmethod
    def check_dfa_acceptance(input_str):
        """Simulate DFA for strings ending with '01'"""
        current_state = DFAStringChecker.Q0
        
        for char in input_str:
            current_state = DFAStringChecker.transition(current_state, char)
        
        # String is accepted if we end in state Q2
        return current_state == DFAStringChecker.Q2

def main():
    input_str = input("Enter a binary string: ")
    
    if DFAStringChecker.is_valid_binary_string(input_str):
        if DFAStringChecker.check_dfa_acceptance(input_str):
            print("Output: Accepted")
        else:
            print("Output: Rejected")
    else:
        print("Error: Input must contain only 0s and 1s")

# Test with sample inputs
if __name__ == "__main__":
    # Test cases
    test_cases = ["1101", "1110", "01", "101", "0001", "100", "0", "1", ""]
    
    print("Testing DFA with sample inputs:")
    print("-" * 30)
    
    for test in test_cases:
        result = "Accepted" if DFAStringChecker.check_dfa_acceptance(test) else "Rejected"
        print(f"Input: {test:6} -> Output: {result}")
    
    print("\n" + "=" * 30)
    print("Now you can test your own input:")
    main()

    def check_dfa_acceptance(input_str):
    """Simulate DFA for strings ending with '01'"""
    # States: Q0=0 (start), Q1=1, Q2=2 (accept)
    current_state = 0  # Start at Q0
    
    for char in input_str:
        if current_state == 0:  # Q0
            current_state = 1 if char == '0' else 0
        elif current_state == 1:  # Q1
            current_state = 2 if char == '1' else 1
        elif current_state == 2:  # Q2
            current_state = 1 if char == '0' else 0
    
    return current_state == 2  # Accepted if final state is Q2

def main():
    input_str = input("Enter a binary string: ")
    
    # Validate input contains only 0s and 1s
    if all(char in '01' for char in input_str):
        if check_dfa_acceptance(input_str):
            print("Output: Accepted")
        else:
            print("Output: Rejected")
    else:
        print("Error: Input must contain only 0s and 1s")

# Run the program
if __name__ == "__main__":
    main()
